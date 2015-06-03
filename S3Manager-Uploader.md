# Managed Uploads

The S3 Manager provides the `Uploader` to manage uploading files to S3. `Uploader` will automatically determine if the upload can be split into smaller parts and uploaded in parallel. The number of parallel uploads and size of uploaded parts are fully customizable.

The `Uploader` is available via the `github.com/awslabs/aws-sdk-go/service/s3/s3manager` package.

## Configuration Options (`UploadOptions`)

The `Uploader` has several configuration options available to drive how the file will be uploaded. The most common of these options is:

* PartSize &mdash; The buffer size in bytes of each uploaded part.
* Concurrency &mdash; The number of parts to upload in parallel.

See [s3manager.Uploader](https://godoc.org/github.com/awslabs/aws-sdk-go/service/s3/s3manager#Uploader) API for more details.

## Uploading

Uploading files to S3 with the manager is very simple to use, and very similar to using the s3.PutObject() operation.

```go
uploader := s3manager.NewUploader(nil)
result, err := uploader.Upload(&s3manager.UploadInput{
 Bucket: &uploadBucket,
 Key:    &uploadFileKey,
 Body:   uploadFile,
})
```

### Body io.Reader vs io.ReadSeeker

The Body field of `s3manager.Upload.Input` is an io.Reader, but also will take advantage of readers which satisfy the io.Seeker interface. If a Body is an io.Seeker the uploader does not need to buffer the body contents prior to sending. If the Body is just an io.Reader and not an io.Seeker the bytes of the reader need to be buffered for each part before that part is uploaded.

#### io.ReadSeeker

If Body is an io.ReadSeeker `Uploader` will calculate the expected number of parts prior to uploading the file to S3. If `Uploader` determines that the current `UploadOptions.PartSize` requires more than 10,000 parts to upload the file, it will adjust PartSize to need fewer parts.

#### io.Reader

It is important to note that when Body's reader is not an io.Seeker increasing the `UploadOptions.PartSize` or `UploadOptions.Concurrency` will significantly increase the amount of memory (RAM) needed by the uploader. The amount of memory needed when uploading an io.Reader is approximately PartSize * Concurrency. If PartSize is 100MB and Concurrency is 10, the memory needed will be at least 1GB.

Since a io.Reader Body has not capabilities to determine its size prior to reading the `Uploader` would not know how many possible parts are going to be uploaded. Because of this the `Uploader` may hit the S3 10,000 part upload limit. **If the Uploader uploads more than 10,000 parts the upload will fail and return an error**

### Handling Partial Uploads

If uploading to S3 fails the `Uploader` will automatically cleanup the uploaded parts, using the S3 operation AbortMultipartUpload to delete the object parts. This functionality is configurable via `UploadOptions.LeavePartsOnError`. This is done to ensure failed upload parts do not continue to consume S3 storage space.

If `LeavePartsOnError` is true the `Uploader` will not delete these parts, and you will need to manage the parts. This functionality is useful if you would like to resume failed partial uploads.  To extract the UploadID from the error message returned by `Uploader.Upload` use the following logic:

```go
result, err := uploader.Upload(&s3manager.UploadInput{...})
if err != nil {
  // Handle the request error. Determine if the request error is a
  // MultiUploadFailure, extract the UploadID, and process the failure
  if multiErr, ok := err.(s3manager.MultiUploadFailure); ok {
    uploadID := multiErr.UploadID()
    // Use the UploadID when resuming
  }
}
```

## Usage Examples

The following are a examples using the `Uploader` to upload content to S3 in a few scenarios.

### Upload Folder to S3

Using Go's filepath.Walk the list of files can be recursively gathered, and uploaded to the S3 bucket specified. The key of the S3 Object will be uploaded to bucket name/prefix/file's relative path to localPath.

```go
package main

import (
	"log"
	"os"
	"path/filepath"

	"github.com/awslabs/aws-sdk-go/aws"
	"github.com/awslabs/aws-sdk-go/service/s3/s3manager"
)

var (
	localPath string
	bucket    string
	prefix    string
)

func init() {
	if len(os.Args) != 4 {
		log.Fatalln("Usage:", os.Args[0], "<local path> <bucket> <prefix>")
	}
	localPath = os.Args[1]
	bucket = os.Args[2]
	prefix = os.Args[3]
}

func main() {
	walker := make(fileWalk)
	go func() {
		// Gather the files to upload by walking the path recursively.
		if err := filepath.Walk(localPath, walker.Walk); err != nil {
			log.Fatalln("Walk failed:", err)
		}
		close(walker)
	}()

	// For each file found walking upload it to S3.
	uploader := s3manager.NewUploader(nil)
	for path := range walker {
		rel, err := filepath.Rel(localPath, path)
		if err != nil {
			log.Fatalln("Unable to get relative path:", path, err)
		}
		file, err := os.Open(path)
		if err != nil {
			log.Println("Failed opening file", path, err)
			continue
		}
		result, err := uploader.Upload(&s3manager.UploadInput{
			Bucket: &bucket,
			Key:    aws.String(filepath.Join(prefix, rel)),
			Body:   file,
		})
		if err != nil {
			log.Fatalln("Failed to upload", path, err)
		}
		log.Println("Uploaded", path, result.Location)
	}
}

type fileWalk chan string

func (f fileWalk) Walk(path string, info os.FileInfo, err error) error {
	if err != nil {
		return err
	}
	if !info.IsDir() {
		f <- path
	}
	return nil
}
```

### Upload file to S3, Post location to SQS

This example highlights the simplicity of using the upload manager to send a file to S3, and post the uploaded file's location as a message into to a SQS queue.

```go
package main

import (
	"log"
	"os"

	"github.com/awslabs/aws-sdk-go/aws"
	"github.com/awslabs/aws-sdk-go/service/s3/s3manager"
	"github.com/awslabs/aws-sdk-go/service/sqs"
)

// Uploads a file to a specific bucket in S3 with the filename
// as the Object's key. Once uploaded a message will be sent
// to a queue.
func main() {
	if len(os.Args) != 4 {
		log.Fatalln("Usage:", os.Args[0], "<bucket> <queue> <file>")
	}

	file, err := os.Open(os.Args[3])
	if err != nil {
		log.Fatal("Open failed:", err)
	}
	defer file.Close()

	// Upload the file to S3 using the S3 Manager
	uploader := s3manager.NewUploader(nil)
	uploadRes, err := uploader.Upload(&s3manager.UploadInput{
		Bucket: aws.String(os.Args[1]),
		Key:    aws.String(file.Name()),
		Body:   file,
	})
	if err != nil {
		log.Fatalln("Upload failed:", err)
	}

	// Get the Queue's URL that the message will be posted to
	svc := sqs.New(nil)
	urlRes, err := svc.GetQueueURL(&sqs.GetQueueURLInput{
		QueueName: aws.String(os.Args[2]),
	})
	if err != nil {
		log.Fatalln("GetQueueURL failed:", err)
	}

	// Send the Message to the Queue
	_, err = svc.SendMessage(&sqs.SendMessageInput{
		MessageBody: &uploadRes.Location,
		QueueURL:    urlRes.QueueURL,
	})
	if err != nil {
		log.Fatalln("SendMessage failed:", err)
	}
}
```
