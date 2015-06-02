# Managed Downloads

The S3 Manager provides the `Downloader` to manage downloading files from S3. `Downloader` will automatically determine if the file being downloaded can be parallel parts. The maximum number of parallel parts being downloaded at once, and size in bytes of each part are fully customizable.

The `Downloader` is available via the `github.com/awslabs/aws-sdk-go/service/s3/s3manager` package.

## Configuration Options (`DownloadOptions`)

The `Downloader` has configuration options available to drive how the file will be downloaded. The most common of these options is:

* PartSize &mdash; The buffer size in bytes of each downloaded part.
* Concurrency &mdash; The number of parts to download in parallel.

See [DownloadOptions](https://godoc.org/github.com/awslabs/aws-sdk-go/service/s3/s3manager#DownloadOptions) API for more details.

## Downloading

Downloading files with the manager is very simple to use, and similar to using s3.GetObject() operation.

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

### Download Objects Listed in a Bucket
