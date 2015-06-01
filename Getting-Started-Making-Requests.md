# Making Requests

In the Go SDK there are two methods of making service operation requests. Calling the operation direction, or calling its request form. Calling the operation directly will address most use cases. <operationName>Request is also available to pre build and sign requests before sending them. This is useful if the request will be sent at a later time or when used with a custom concurrency model.

## Calling Operations Directly

Calling the operation directly will block as the request is built, signed, send, and response available. If an error occurs at any stage in the process the operation function will return the error. Like the general Go convention Output structure should be considered invalid.

```go
result, err := s3Svc.GetObject(&s3.GetObjectInput{...})
// result is a *s3.GetObjectOutput struct pointer
// err is a error which can be cast to awserr.Error.
```

## Calling Operations with Request

Calling the request version of the operation, <operationName>Request provides a simple way to separate the stages a request is built, signed, and sent. Unlike calling the operation directly the request method will return immediately returning a request and output result. Similar to calling the operation directly the output result is not valid until `req.Send()` returns, and there is no error.

```go
result, req := s3Svc.GetObjectRequest(&s3.GetObjectInput{...})
// result is a *s3.GetObjectOutput struct pointer, not populated until req.Send() returns
// req is a *aws.Request struct pointer. Used to Send request.
if err := req.Send(); err != nil {
    // process error
    return
}
// Process Result
```

This pattern also opens up your application to delay building or signing a request until a later point in time. Because of this, calling `req.Build()` or `req.Sign()` will pre build and sign the request, and that request will be ready to send immediately when `req.Send()` is called.

## Handling Request Result

Both operation and operation request will provide a result output struct and error. In both cases the result output struct is only valid if the request sent returns without error. If there is no error the result output struct will be populated with the results from the request.

The shape of each result output struct is dependant on the API cal

### Handling Errors

See [Error Handling](Getting-Started-Error-Handling) for more information on how to handle errors.
