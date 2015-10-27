# SDK Examples

All of these examples assume that the AWS library is required, credentials are loaded via environment variables (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`), and the region is set via the `session.Session`'s `aws.Config.Region` value. Creating a new session will automatically look for the AWS Region in the `AWS_REGION` environment variable.

## Basic Usage Example

The following example shows basic usage of the SDK:

```Go
// Import the AWS SDK for Go
import (
    "log"
    "github.com/aws/aws-sdk-go/aws"
	"github.com/aws/aws-sdk-go/aws/session"
    "github.com/aws/aws-sdk-go/service/s3"
)

/**
 * Don't hard-code your credentials!
 * Export the following environment variables instead:
 *
 * export AWS_ACCESS_KEY_ID='AKID'
 * export AWS_SECRET_ACCESS_KEY='SECRET'
**/

func main() {
	// Create the session our S3 client will use to make API calls.
	// The session will use "us-east-1" for AWS requests.
	sess := session.New(&aws.Config{Region: aws.String("us-east-1")})

	// Create a bucket using bound parameters and put something in it.
	// Make sure to change the bucket name from "myBucket" to something unique.
	bucketName := "myBucket"

	svc := s3.New(sess);
	result, err := svc.CreateBucket(&s3.CreateBucketInput{
    	Bucket: &bucketName,
	})
	if err != nil {
    	log.Println(err)
	    return
	}

	log.Println("Successfully created bucket", bucketName, "in", *result.Location)
}
```

## Amazon Elastic Compute Cloud (Amazon EC2)

### Amazon EC2: Creating an Instance with Tags (`RunInstances`, `CreateTags`)

The Amazon EC2 API has two distinct operations for creating instances and attaching tags to instances. In order to create an instance with tags, you can call both of these operations in series. The following example adds a `Name` tag to a new instance, which the Amazon EC2 console recognizes and displays in the Name field of the instance list.

```go
svc := ec2.New(session.New())

params := &ec2.RunInstancesInput{
    ImageId:      aws.String("ami-1624987f"),
    InstanceType: aws.String("t1.micro"),
    MinCount:     1,
    MaxCount:     1,
}

runResult, err := svc.RunInstances(params)
if err != nil {
    log.Println("Could not create instance", err)
    return
}

log.Println("Created instance", *runResult.Instances[0].InstanceID)

// Add tags to the instance
createResult, err := svc.CreateTags(&ec2.CreateTags{
    Resources: []*string{runResult.Instances[0].InstanceID},
    Tags:      []*ec2.Tag{
        &ec2.Tag{
            Key:   aws.String("Name"),
            Value: aws.String("instanceName"),
        },
    },
})
if err != nil {
    log.Println("Could not create tags for instance", instanceID, err)
}

log.Println("Successfully tagged instance")
```

Note that you can add up to 10 tags to an instance, and they can be all added in a single call to `CreateTags`.

## Amazon Simple Storage Service (Amazon S3)

### Amazon S3: List All of Your Buckets (`ListBuckets`)

The following example lists all buckets associated with your AWS account:

```go
svc := s3.New(session.New())
result,  err := svc.ListBuckets(&s3.ListBucketsInput{})
if err != nil {
    log.Println("Failed to list buckets", err)
    return
}

log.Println("Buckets:")
for _, bucket := range result.Buckets {
    log.Printf("%s : %s\n", *bucket.Name, bucket.CreationDate)
}
```

### Amazon S3: Create a New Bucket and Object (`CreateBucket`, `PutObject`)

The following example puts the string `Hello!` inside the object `myKey` of bucket `myBucket`:

```go
bucket := "myBucket"
key := "myKey"

svc := s3.New(session.New())
result, err := svc.CreateBucket(&s3.CreateBucketInput{
    Bucket: &bucket,
})
if err != nil {
    log.Println("Failed to create bucket", err)
    return
}

uploadResult, err := svc.PutObject(&s3.PutObjectInput{
    Body:   strings.NewReader("Hello!"),
    Bucket: &bucket,
    Key:    &key,
})
if err != nil {
    log.Printf("Failed to upload data to %s/%s, %s\n", bucket, key, err)
    return
}

log.Printf("Successfully created bucket %s and uploaded data with key %s\n", bucket, key);
```

### Amazon S3: Uploading an arbitrarily sized stream using S3 upload manager (`PutObject`)

The following example gzips a large file and uploads it to S3 as a stream:

```go
package main

import (
    "compress/gzip"
    "io"
    "log"
    "os"

    "github.com/aws/aws-sdk-go/aws"
    "github.com/aws/aws-sdk-go/service/s3/s3manager"
)

func main() {
    file, err := os.Open("upload_file")
    if err != nil {
        log.Fatal("Failed to open file", err)
    }

    // Note required, but you could zip the file prior to uploading it
    // using io.Pipe read/writer to stream gzip'ed file contents.
    reader, writer := io.Pipe()
    go func() {
        gw := gzip.NewWriter(writer)
        io.Copy(gw, file)

        file.Close()
        gw.Close()
        writer.Close()
    }()

    uploader := s3manager.NewUploader(session.New())
    result, err := uploader.Upload(&s3manager.UploadInput{
        Body:   reader,
        Bucket: aws.String("myBucket"),
        Key:    aws.String("myKey"),
    })
    if err != nil {
        log.Fatalln("Failed to upload", err)
    }

    log.Println("Successfully uploaded to", result.Location)
}
```

### Amazon S3: Streaming Objects to Files on Disk (`GetObject`)

You can use `io.Copy` on a request object to copy the operation's response stream to a file on disk. This is especially useful when streaming objects to io.Writers like the filesystem. The following example shows how you can stream an object form Amazon S3 directly to a file on disk:

```go
svc := s3.New(session.New())
result, err := svc.GetObject(&s3.GetObjectInput{
    Bucket: aws.String("myBucket"),
    Key:    aws.String("myKey"),
})
if err != nil {
    log.Fatal("Failed to get object", err)
}

file, err := os.Create("myFile")
if err != nil {
    log.Fatal("Failed to create file", err)
}
if n, err := io.Copy(file, result.Body); err != nil {
    log.Fatal("Failed to copy object to file", err)
}
result.Body.Close()
file.Close()
```

### Amazon S3: Getting a pre-signed URL for a GetObject operation (`Presign`)

A pre-signed URL allows you to give one-off access to other users who may not have direct access to execute the operations. Pre-signing generates a valid URL signed with your credentials that any user can access. The SDK does not have a default expiry time so one must be provided.

To generate a simple pre-signed URL that allows any user to view the contents of a private object in a bucket you own, you can use the following call to

```go
svc := s3.New(session.New())
req, _ := svc.GetObjectRequest(&s3.GetObjectInput{
    Bucket: &myBucket,
    Key:    &myKey,
})
urlStr := req.Presign()
log.Println("The URL is", urlStr)
```

If the credentials have not been retrieved prior to calling `Presign()`, they will be retrieved while pre-signing the request.

### Amazon S3: Getting a pre-signed URL for a PUT operation with a specific payload

If a Body parameter is passed to the payload of a pre-signed PUT object operation and checksums are being computed, the SDK will generate the URL with a Content-MD5 representing the expected payload contents. You can use this functionality to generate pre-signed PUT operations that require a specific payload to be uploaded by the consumer of the URL. To generate such a URL, simply provide a Body property to the parameter list:


```go
svc := s3.New(session.New())
req, _ := svc.PutObjectRequest(&s3.PutObjectInput{
    Bucket: aws.String("myBucket"),
    Key:    aws.String("myKey"),
    Body:   strings.NewReader("EXPECTED CONTENTS"),
})
str, err := req.Presign(15 * time.Minute)

log.Println("The URL is:", str, " err:", err)
```

You can also omit the Body parameter to generate a URL that allows a user to write any contents to the given object:

```go
svc := s3.New(session.New())
req, _ := svc.PutObjectRequest(&s3.PutObjectInput{
    Bucket: aws.String("myBucket"),
    Key:    aws.String("myKey"),
})
str, err := req.Presign(15 * time.Minute)

log.Println("The URL is:", str, " err:", err)
```

### Amazon S3: Controlling Expires time with pre-signed URLs

In the example above the pre-signed URL will expire in 15 minutes. The expiration can be controlled with a `time.Duration` parameter to `Presign()`.

```go
svc := s3.New(session.New())
req, _ := svc.GetObjectRequest(&s3.GetObjectInput{
    Bucket: aws.String("myBucket"),
    Key:    aws.String("myKey"),
})

// Presign a request with 1 minute expiration.
str, err := req.Presign(1 * time.Minute)

log.Println("The URL is:", str, " err:", err)
```

## Amazon DynamoDB

### Amazon DynamoDB: Listing Tables (`ListTables`)

The following example will list all tables in a DynamoDB instance:

```go
svc := dynamodb.New(session.New())
result, err := svc.ListTables(&dynamodb.ListTablesInput{})
if err != nil {
    log.Println(err)
    return
}

log.Println("Tables:")
for _, table := range result.Tables {
    log.Println(*table)
}
```

## Amazon Glacier

### Amazon Glacier: Creating a Vault (`CreateVault`)

The following example creates a vault named "YOUR_VAULT_NAME":

```go
svc := glacier.New(session.New())
_, err := svc.CreateVault(&glacier.CreateVaultInput{
    VaultName: aws.String("YOUR_VAULT_NAME"),
}
if err != nil {
    log.Println(err)
    return
}
log.Println("Created vault!")
```

### Amazon Glacier: Uploading an Archive (`UploadArchive`)

**Note: this example assumes you have already created a vault named "YOUR_VAULT_NAME"**

The following example will upload a single reader object as an entire archive. The SDK will automatically compute the tree hash checksum for the data being uploaded, though you can override it by passing your own `Checksum` parameter.

```go
vaultName := "YOUR_VAULT_NAME"

svc := glacier.New(session.New())
result, err := svc.UploadArchive(&glacier.UploadArchiveInput{
    AccountID: aws.String("-"),
    VaultName: &vaultName,
    Body:      bytes.NewReader(make([]byte, 2 * 1024 * 1024)) // 2 MB buffer
})
if err != nil {
    log.Println("Error uploading archive.", err)
    return
}

log.Println("Uploaded to archive", *result.ArchiveID)
```
