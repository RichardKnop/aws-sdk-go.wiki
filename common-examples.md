# Examples of Using the SDK

<abstract>Use code examples to write your own Go applications.</abstract>

The AWS SDK for Go examples can help you write your own applications. The examples assume you have already set up and configured the SDK (that is, all required packages are imported and your credentials and region are set). For more information, see [Setting Up](setting-up) and [SDK Configuration](configuring-sdk).

## Amazon EC2

### Create an Instance with Tags

The Amazon EC2 service has an operation for creating instances (`RunInstances`) and another for attaching tags to instances (`CreateTags`). To create an instance with tags, call both of these operations in series. The following example creates an instance and then adds a `Name` tag to the instance. The Amazon EC2 console displays the value of the `Name` tag in its list of instances.

```go
svc := ec2.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
// Specify the details of the instance that you want to create.
runResult, err := svc.RunInstances(&ec2.RunInstancesInput{
    // An Amazon Linux AMI ID for t2.micro instances in the us-west-2 region
    ImageId:      aws.String("ami-e7527ed7"),
    InstanceType: aws.String("t2.micro"),
    MinCount:     aws.Int64(1),
    MaxCount:     aws.Int64(1),
})

if err != nil {
    log.Println("Could not create instance", err)
    return
}

log.Println("Created instance", *runResult.Instances[0].InstanceId)

// Add tags to the created instance
_ , errtag := svc.CreateTags(&ec2.CreateTagsInput{
    Resources: []*string{runResult.Instances[0].InstanceId},
    Tags: []*ec2.Tag{
        {
            Key:   aws.String("Name"),
            Value: aws.String("MyFirstInstance"),
        },
    },
})
if errtag != nil {
    log.Println("Could not create tags for instance", runResult.Instances[0].InstanceId, errtag)
    return
}

log.Println("Successfully tagged instance")
```

You can add up to 10 tags to an instance. You can add them all in a single `CreateTags` operation.

## Amazon S3

### List All Buckets

The following example uses the Amazon S3 `ListBuckets` operation to list all buckets in your AWS account:

```go
bucket := "myBucket"
key := "TestFile.txt"

svc := s3.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
_, err := svc.CreateBucket(&s3.CreateBucketInput{
    Bucket: &bucket,
})
if err != nil {
    log.Println("Failed to create bucket", err)
    return
}

if err = svc.WaitUntilBucketExists(&s3.HeadBucketInput{Bucket: &bucket}); err != nil {
    log.Printf("Failed to wait for bucket to exist %s, %s\n", bucket, err)
    return
}

_, err = svc.PutObject(&s3.PutObjectInput{
    Body:   strings.NewReader("Hello World!"),
    Bucket: &bucket,
    Key:    &key,
})
if err != nil {
    log.Printf("Failed to upload data to %s/%s, %s\n", bucket, key, err)
    return
}

log.Printf("Successfully created bucket %s and uploaded data with key %s\n", bucket, key)

```

### Create a New Bucket and Object

 The Amazon S3 `CreateBucket` operation creates a bucket in your account. You must specify a globally unique name for the bucket. The `PutObject` operation creates a file in a bucket. The following example uses these two operations to create a bucket and add to it a text file with the string `Hello World!`:

```go
bucket := "myBucket"
key := "TestFile.txt"

svc := s3.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
result, err := svc.CreateBucket(&s3.CreateBucketInput{
    Bucket: &bucket,
})
if err != nil {
    log.Println("Failed to create bucket", err)
    return
}

uploadResult, err2 := svc.PutObject(&s3.PutObjectInput{
    Body:   strings.NewReader("Hello World!"),
    Bucket: &bucket,
    Key:    &key,
})
if err2 != nil {
    log.Printf("Failed to upload data to %s/%s, %s\n", bucket, key, err)
    return
}

log.Printf("Successfully created bucket %s and uploaded data with key %s\n", bucket, key);
```

### Upload an Arbitrarily Sized Stream with Amazon S3 Upload Manager

The Amazon S3 Upload Manager uploads large files to Amazon S3 in smaller parts, in parallel. The following example gzips a large file and uploads it to Amazon as a stream:

```go
package main

import (
    "compress/gzip"
    "io"
    "log"
    "os"

    "github.com/aws/aws-sdk-go/aws"
    "github.com/aws/aws-sdk-go/aws/session"
    "github.com/aws/aws-sdk-go/service/s3/s3manager"
)

func main() {
    file, err := os.Open("upload_file")
    if err != nil {
        log.Fatal("Failed to open file", err)
    }

    // Not required, but you could zip the file before uploading it
    // using io.Pipe read/writer to stream gzip'd file contents.
    reader, writer := io.Pipe()
    go func() {
        gw := gzip.NewWriter(writer)
        io.Copy(gw, file)

        file.Close()
        gw.Close()
        writer.Close()
    }()
    uploader := s3manager.NewUploader(session.New(&aws.Config{Region: aws.String("us-west-2")}))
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

### Download a File with the Amazon S3 Download Manager

The Amazon S3 Download Manager makes it easy to download large files in smaller parts, in parallel. The following example uses the Download Manager to write a file from Amazon S3 to disk: 

```go
file, err := os.Create("download_file")
if err != nil {
    log.Fatal("Failed to create file", err)
}
defer file.Close()

downloader := s3manager.NewDownloader(session.New(&aws.Config{Region: aws.String("us-west-2")}))
numBytes, err := downloader.Download(file,
    &s3.GetObjectInput{
        Bucket: aws.String("myBucket"),
        Key:    aws.String("myKey"),
    })
if err != nil {
    fmt.Println("Failed to download file", err)
    return
}

fmt.Println("Downloaded file", file.Name(), numBytes, "bytes")
```

### Generate a Pre-signed URL for a GetObject Operation

A pre-signed URL allows you to grant temporary access to users who don't have permission to directly run AWS operations in your account. A pre-signed URL is signed with your credentials and can be used by any user. To generate a pre-signed URL, use the `Presign()` method on the request object. You must set an expiration value because the SDK does not set one by default.

The following example generates a pre-signed URL that enables you to temporarily share a file without making it public. Anyone with access to the URL can view the file.

```go
svc := s3.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
req, _ := svc.GetObjectRequest(&s3.GetObjectInput{
    Bucket: aws.String("myBucket"),
    Key:    aws.String("myKey"),
})
urlStr, err := req.Presign(15 * time.Minute)

if err != nil {
    log.Println("Failed to sign request", err)
}

log.Println("The URL is", urlStr)
```

If the SDK has not retrieved your credentials before calling `Presign()`, it will get them to generate the pre-signed URL.

### Generate a Pre-signed URL for an Amazon S3 PUT Operation With a Specific Payload

You can generate a pre-signed URL for a PUT operation that checks whether users upload the correct content. When the SDK pre-signs a request, it computes the checksum of the request body and generates an MD5 checksum that is included in the pre-signed URL. Users must upload the same content that produces the same MD5 checksum generated by the SDK; otherwise, the operation fails.

The following example adds a Body field to generate a pre-signed PUT operation that requires a specific payload to be uploaded by users:

```go
svc := s3.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
req, _ := svc.PutObjectRequest(&s3.PutObjectInput{
    Bucket: aws.String("myBucket"),
    Key:    aws.String("myKey"),
    Body:   strings.NewReader("EXPECTED CONTENTS"),
})
str, err := req.Presign(15 * time.Minute)

log.Println("The URL is:", str, " err:", err)
```

If you omit the Body field, users can write any contents to the given object.

## Amazon DynamoDB

### List Tables

The following example uses the Amazon DynamoDB `ListTables` operation to list all tables for the region you specified (us-west-2):

```go
svc := dynamodb.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
result, err := svc.ListTables(&dynamodb.ListTablesInput{})
if err != nil {
    log.Println(err)
    return
}

log.Println("Tables:")
for _, table := range result.TableNames {
    log.Println(*table)
}
```

## Amazon Glacier

### Create a Vault

The following example uses the Amazon Glacier `CreateVault` operation to create a vault named `YOUR_VAULT_NAME`:

```go
svc := glacier.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
_, err := svc.CreateVault(&glacier.CreateVaultInput{
    VaultName: aws.String("YOUR_VAULT_NAME"),
})
if err != nil {
    log.Println(err)
    return
}
log.Println("Created vault!")
```

### Upload an Archive

The following example assumes you have a vault named `YOUR_VAULT_NAME`. It uses the Amazon Glacier `UploadArchive` operation to upload a single reader object as an entire archive. The SDK automatically computes the tree hash checksum for the data to be uploaded.

```go
vaultName := "YOUR_VAULT_NAME"

svc := glacier.New(session.New(&aws.Config{Region: aws.String("us-west-2")}))
result, err := svc.UploadArchive(&glacier.UploadArchiveInput{
    AccountId: aws.String("-"),
    VaultName: &vaultName,
    Body:      bytes.NewReader(make([]byte, 2*1024*1024)), // 2 MB buffer
})
if err != nil {
    log.Println("Error uploading archive.", err)
    return
}

log.Println("Uploaded to archive", *result.ArchiveId)
```
