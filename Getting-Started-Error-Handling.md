# Error Handling

When an error occurs the SDK's API will return it wrapped within a Go error interface type. All errors returned by the SDK will also satisfy the aws/awserr Error interface. To get the error string of the errors without performing special handling just use the Error() method and it will return a formatted string with the SDK error message.

```go
if err != nil {
    if awsErr, ok := err.(awserr.Error); ok {
        // process SDK error
    }
}
```

## Error (`aws/awserr: Error`)

All errors returned by the SDK will be backed by a concrete type which will satisfy the `awserr.Error` interface. These methods provide basic information detailing the error which occurred with a classification, and description of the error.

* `Code` &mdash; A classification code the individual errors are grouped by.
* `Message` &mdash; Describes the error providing more detailed information.
* `OrigErr` &mdash; The underlying original error of type `error` which is wrapped by the `awserr.Error`. This error value may also be another `awserr.Error`.

The `awserr.Error` also adheres to the `error` interface and can be used as a generic Go `error` type.

## Extra Error Information

In addition to `awserr.Error` there are additional error information which may be available. These additional interfaces provide additional useful information about an error.

### RequestFailure

The `RequestFailure` interface is a super-set of the `awserr.Error` interface and can be used to extract additional request failure specific information from an error returned by an SDK API. Because `RequestFailure` is a super-set of the `awserr.Error` interface all `awserr.Error` methods are also available on `RequestFailure`.

* `StatusCode` &mdash; The HTTP status code of the service response.
* `RequestID` &mdash; The service request ID returned by the service response. Helpful when reporting issues to customer service.

```go
resp, err := s3Svc.ListBuckets(&s3.ListBucketsInput{})
if err != nil {
    if awsErr, ok := err.(awserr.Error); ok {
        // Generic AWS Error with Code, Message, and original error (if any)
        fmt.Println(awsErr.Code(), awsErr.Message(), awsErr.OrigErr())
        if reqErr, ok := err.(awserr.RequestFailure); ok {
            // A service error occurred
            fmt.Println(reqErr.StatusCode(), reqErr.RequestID())
        }
    } else {
        fmt.Println(err.Error())
    }
}
```

### Specific Error Interfaces

In addition to the generic error interfaces packages may also provide their own interface where additional information is useful.

For example, service/s3/s3manager provides a `MultiUploadFailure` interface to extract the UploadID from a multipart upload which failed. The UploadID is helpful when manually cleaning up from a failed multipart upload. See [s3manager.Uploader](S3Manager-Uploader) for more information.

```go
output, err := s3manager.Upload(svc, input, opts)
if err != nil {
    if multierr, ok := err.(MultiUploadFailure); ok {
        // Process error and its associated uploadID
        fmt.Println("Error:", multierr.Code(), multierr.Message(), multierr.UploadID())
    } else {
        // Process error generically
        fmt.Println("Error:", err.Error())
    }
}
```
