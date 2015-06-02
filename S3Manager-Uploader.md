# Managed Uploads

The S3 Manager provides the `Uploader` to manage uploading files to S3. `Uploader` will automatically determine if the upload can be split into smaller parts and uploaded in parallel. The number of parallel uploads and size of uploaded parts are fully customizable.

The `Uploader` is available via the `github.com/awslabs/aws-sdk-go/service/s3/s3manager` package.

## Configuration Options (`UploadOptions`)

The `Uploader` has several configuration options available to drive how the file will be uploaded. The most common of these options is:

* PartSize &mdash; The buffer size in bytes of each uploaded part.
* Concurrency &mdash; The number of parts to upload in parallel.

See [s3manager.Uploader](https://godoc.org/github.com/awslabs/aws-sdk-go/service/s3/s3manager#Uploader) API for more details.

## Uploading

Uploading files with the manager is very simple to use, and very similar to using s3.PutObject().

```go
uploader := s3manager.NewUploader(nil)
result, err := uploader.Upload(&s3manager.UploadInput{
 Bucket: &uploadBucket,
 Key:    &uploadFileKey,
 Body:   uploadFile,
})
```

## Usage Examples

The following are a examples using the `Uploader` to upload content to S3 in a few scenarios.

### Upload Folder to S3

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

func main() {
	if len(os.Args) != 4 {
		log.Fatalln("Usage:", os.Args[0], "<bucket> <queue> <file>")
	}

	file, err := os.Open(os.Args[3])
	if err != nil {
		log.Fatal("Open failed:", err)
	}
	defer file.Close()

	uploader := s3manager.NewUploader(nil)
	uploadRes, err := uploader.Upload(&s3manager.UploadInput{
		Bucket: aws.String(os.Args[1]),
		Key:    aws.String(file.Name()),
		Body:   file,
	})
	if err != nil {
		log.Fatalln("Upload failed:", err)
	}

	svc := sqs.New(nil)
	urlRes, err := svc.GetQueueURL(&sqs.GetQueueURLInput{
		QueueName: aws.String(os.Args[2]),
	})
	if err != nil {
		log.Fatalln("GetQueueURL failed:", err)
	}

	_, err = svc.SendMessage(&sqs.SendMessageInput{
		MessageBody: &uploadRes.Location,
		QueueURL:    urlRes.QueueURL,
	})
	if err != nil {
		log.Fatalln("SendMessage failed:", err)
	}
}
```
