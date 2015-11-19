# Sessions

<abstract>Use sessions to define configurations for service clients.</abstract>

In the AWS SDK for Go, a session is an object that contains configuration information for [service clients](making-requests), which you use to interact with AWS services. For example, sessions can include information about the region where requests will be sent, which credentials to use, or additional request handlers. Whenever you create a service client, you must specify a session. For more information about sessions, see the [`session`](http://docs.aws.amazon.com/sdk-for-go/api/aws/session.html) package in the *AWS SDK for Go API Reference*.
  
The following example creates a session that uses the default configuration and request handlers:

```go
sess := session.New()
```

The SDK provides a [default configuration](http://docs.aws.amazon.com/sdk-for-go/api/aws/defaults.html), which is used by all sessions unless you override a field. For example, you can specify an AWS region when you create a session by using the `aws.Config` struct:

```go
sess := session.New(&aws.Config{
	Region: aws.String("us-west-2")
})
```

You can also use the builder pattern to define a session so that you don't have to use pointers, as shown in the following example:

```go
config := aws.NewConfig().WithRegion("us-west-2")
sess := session.New(config)
```

Use the method you prefer. For more information about the fields you can specify, see the [`aws.Config`](http://docs.aws.amazon.com/sdk-for-go/api/aws/Config.html) struct in the *AWS SDK for Go API Reference*.

## Adding Handlers

You can add handlers to a session for processing HTTP requests. All service clients that use the session inherit the handlers. For example, the following handler logs every request and its payload made by a service client:

```go
sess := session.New()
sess.Handlers.Send.PushFront(func(r *request.Request) {
    logger.Println("Request: %s/%s, Payload: %s", r.ClientInfo.ServiceName, r.Operation, r.Params)
})
```

## Copying a Session

You can use the `Copy` method to create copies of sessions. Copying sessions is useful when you want to create multiple sessions that have similar settings. Each time you copy a session, you can specify different values for any field. For example, the following snippet copies the `sess` session while overriding the `Region` field to `us-east-1`:

```go
sess2 := sess.Copy(&aws.Config{Region: aws.String("us-east-1")})
```