# Managed Downloads

The S3 Manager provides the `Downloader` to manage downloading files from S3. `Downloader` will automatically determine if the file being downloaded can be parallel parts. The maximum number of parallel parts being downloaded at once, and size in bytes of each part are fully customizable.

The `Downloader` is available via the `github.com/awslabs/aws-sdk-go/service/s3/s3manager` package.

## Configuration Options (`DownloadOptions`)

The `Downloader` has configuration options available to drive how the file will be downloaded. The most common of these options is:

* PartSize &mdash; The buffer size in bytes of each downloaded part.
* Concurrency &mdash; The number of parts to download in parallel.

See [s3manager.Downloader](https://godoc.org/github.com/awslabs/aws-sdk-go/service/s3/s3manager#Downloader) API for more details.

## Downloading

Downloading objects from S3 with the manager is very simple to use, and similar to using the s3.GetObject() operation.

```go
downloader := s3manager.NewDownloader(nil)
numBytes, err := downloader.Download(downloadFile,
  &s3.GetObjectInput{
    Bucket: &downloadBucket,
    Key:    &downloadFileKey,
})
```

## Usage Examples

The following are examples using the `Downloader` to download content from S3 in a few scenarios.

### Download All Objects in a Bucket

Using pagination the following example gather a list of objects from a S3 bucket and download each of the objects locally.

```go
package main

import (
    "fmt"
    "os"
    "path/filepath"

    "github.com/aws/aws-sdk-go/service/s3"
    "github.com/aws/aws-sdk-go/service/s3/s3manager"
)

var (
    Bucket         = "MyBucket" // Download from this bucket
    Prefix         = "logs/"    // Using this key prefix
    LocalDirectory = "s3logs"   // Into this directory
)

func main() {
    manager := s3manager.NewDownloader(nil)
    d := downloader{bucket: Bucket, dir: LocalDirectory, Downloader: manager}

    client := s3.New(nil)
    params := &s3.ListObjectsInput{Bucket: &Bucket, Prefix: &Prefix}
    client.ListObjectsPages(params, d.eachPage)
}

type downloader struct {
    *s3manager.Downloader
    bucket, dir string
}

func (d *downloader) eachPage(page *s3.ListObjectsOutput, more bool) bool {
    for _, obj := range page.Contents {
        d.downloadToFile(*obj.Key)
    }

    return true
}

func (d *downloader) downloadToFile(key string) {
    // Create the directories in the path
    file := filepath.Join(d.dir, key)
    if err := os.MkdirAll(filepath.Dir(file), 0775); err != nil {
        panic(err)
    }

    // Setup the local file
    fd, err := os.Create(file)
    if err != nil {
        panic(err)
    }

    // Download the file using the AWS SDK
    fmt.Printf("Downloading s3://%s/%s to %s...\n", d.bucket, key, file)
    params := &s3.GetObjectInput{Bucket: &d.bucket, Key: &key}
    d.Download(fd, params)
}
```
