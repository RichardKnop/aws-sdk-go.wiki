# Handling Errors

<abstract>Use the Error interface to handle errors from the AWS SDK for Go or AWS service.</abstract>

The AWS SDK for Go returns errors that satisfy the Go `error` interface type and the `Error` interface in the `aws/awserr` package. You can use the `Error()` method to get a formatted string of the SDK error message without any special handling.

```go
if err != nil {
    if awsErr, ok := err.(awserr.Error); ok {
        // process SDK error
    }
}
```

Errors returned by the SDK are backed by a concrete type that will satisfy the `awserr.Error` interface. The interface has the following methods, which provide classification and information about the error.

* `Code` returns the classification code by which related errors are grouped.
* `Message` returns a description of the error.
* `OrigErr` returns the original error of type `error` that is wrapped by the `awserr.Error` interface, such as a standard library error or a service error.

## Additional Error Information

In addition to the `awserr.Error` interface, you might be able to use other interfaces to get more information about an error.

### Specific Error Interfaces

Other packages might provide their own error interfaces. For example, the `service/s3/s3manager` package provides a `MultiUploadFailure` interface to retrieve the upload ID, which is helpful when you must manually clean up a failed multi-part upload.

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

For more information, see the [s3manager.MultiUploadFailure](http://docs.aws.amazon.com/sdk-for-go/api/service/s3/s3manager/MultiUploadFailure.html) interface in the *AWS SDK for Go API Reference*.