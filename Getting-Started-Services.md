# Using Services

## Supported Services

The SDK currently supports all available AWS services. Each service object in the SDK provides low-level access to every API call in the respective AWS service. The full list of supported services including their operations and parameters are documented in the complete [API reference documentation](https://godoc.org/github.com/aws/aws-sdk-go).

## Constructing a Service

Each service can be constructed with runtime configuration data that is specific to that service object. The service-specific configuration data will be merged on top of a global configuration, so there is no need to re-specify the global settings. For example, an EC2 object can be created for a specific region:

```go
svc := ec2.New(session.New(), &aws.Config{Region: aws.String("us-west-2")})
```

This object will merge the Region `us-west-2` into its copy of the globally provided configuration.

## Passing Parameters to a Service Operation

When calling an operation on a service, you should pass parameters in as option values, similar to the way configuration is passed. For example, to read an object for a given bucket and key in S3, you can pass the following parameters to the `GetObject` method:

```go
svc := s3.New(session.New())
svc.GetObject(&s3.GetObjectInput{
    Bucket: aws.String("bucketName"),
    Key:    aws.String("keyName"),
});
```

Each service operation will have an associated Input struct and generally an Output struct as well. These structs follow the naming pattern of `<operationName>`Input and `<operationName>`Output. Where `<operationName>` is the operation name.

Note that the full parameter documentation for each method is found in each service page in the complete [API reference documentation](http://godoc.org/github.com/aws/aws-sdk-go).

## Using Request Results and Errors

See [Making Requests](Getting-Started-Making-Requests) for more information on how to requests work, and their result output and errors.
