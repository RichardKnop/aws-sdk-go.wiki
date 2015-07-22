# Making Requests

In the Go SDK there are two methods of making service operation requests. Calling the operation directly, or calling its `Request` form. Calling the operation directly will address most use cases. `<operationName>`Request is also useful when pre-signing requests. This is useful if the request will be sent later or when used with a custom concurrency model.

## Calling Operations Directly

Calling the operation directly will block as the request is built, signed, sent, and response received. If an error occurs at any stage in the process the operation will return the error. In the event of an error the `Output` or result structure should be considered invalid.

```go
result, err := s3Svc.GetObject(&s3.GetObjectInput{...})
// result is a *s3.GetObjectOutput struct pointer
// err is a error which can be cast to awserr.Error.
```

## Calling Operations with Request

Calling the request form of the operation, `<operationName>`Request, provides a simple way to separate the stages a request is built, signed, and sent. Unlike calling the operation directly the Request form of the operation will return immediately returning a request and output result. Similar to calling the operation directly the output result is not valid until `req.Send()` returns, and there is no error.

```go
req, result := s3Svc.GetObjectRequest(&s3.GetObjectInput{...})
// result is a *s3.GetObjectOutput struct pointer, not populated until req.Send() returns
// req is a *aws.Request struct pointer. Used to Send request.
if err := req.Send(); err != nil {
    // process error
    return
}
// Process Result
```

This pattern also opens up your application to delay building or signing a request. Calling `req.Build()` or `req.Sign()` will build and sign the request. That request will be ready to send immediately when `req.Send()` is called.

## Handling Request Result

Both operation and Request form will provide a result output struct. In both cases the result output struct is only valid if the request sent returns without error. If there is no error the result output struct will be populated with the results from the request.

In the case of the Request form of the operation the output struct will not be until after Send() is called, and no error was returned.

### Handling Errors

See [Error Handling](Getting-Started-Error-Handling) for more information on how to handle errors.
