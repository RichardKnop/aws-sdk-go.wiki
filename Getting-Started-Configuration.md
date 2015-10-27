# Configuring the SDK

## The Configuration

Configuration in the SDK can be done two different ways:

1. Creating then modifing a `session.Session`. This configuration will apply too all service clients created with the session.
2. Passing extra configuration to a service client's constructor. E.g.:`s3.New(sess, &aws.Config{...})`. This configuration will only apply to this specific service client instance.

Setting the configuration through the session instance is offten the easiest way to get up and running. But, service client level configuration can provide much more controle over your requests. Both of these configuration methods are discuss below.

## Sessions (`session.Session`)

The SDK uses sessions to provide configuration and request handling settings to service clients. Sessions can be created from the SDK's default configuration settings with `session.New()`. This will create a session instance with the SDK's default Config and request handlers set. From this you can pass the session instance into any service client's constructor to create a new client instance.


When creating a session you can also merge additonal custom `aws.Config` configurations into the session instance. This will merge the additional config on top of the SDK's default config. Like the following:
```go
// Create a session, setting the region that will be used by all service clients created with this session instance.
sess := session.New(&aws.Config{Region: "us-west-2"})
```

In addition to being able to merge `aws.Config` values ontop of the SDK's default configuration you can also modify the session instance's `aws.Config` and `request.Handlers` directly after a session has been created. This is a helpful way to add default request handlers which, will be used by all service clients created with the session instance.

```go
// Create a session with default configuration, and add request handlers to log every request
sess := session.New()
sess.Handlers.Send(func(r *request.Handlers) {
	logger.Log("Sending request: %s/%s", r.ClientInfo.ServiceName, r.Operation.Name)
})
```

## Configuration (`aws.Config`)

The `aws.Config` contains several values you can use to configure how the SDK function. The most common settings are:

1. `Credentials` &mdash; for credential management.
2. `Region` &mdash; to set the region for requests.
3. `DisableSSL` &mdash; whether SSL is disabled or not.
4. `MaxRetries` &mdash; to control the number of retries for a request.
5. `Logger` &mdash; a io.Writer to write debug information to get logging information about service requests.

More configuration settings can be found in the [API reference documentation](https://godoc.org/github.com/aws/aws-sdk-go).

The only things you *need* to use the SDK are credentials and a region. Let's discuss how to set them.

### Setting AWS Credentials

**Remember, if you set your AWS credentials in the shared credentials file or via environment variables, the AWS SDK for Go will automatically detect them, and you will not need to perform any manual credential configuration in your application.**

Credentials are the most important thing you need to set when using any AWS SDK. Credentials can be set globally on the `defaults.DefaultConfig` object or per service by passing the credential information to the service's Config directly.

There are a few ways to load credentials. Here they are, in order of recommendation:

1. Loaded from IAM roles for Amazon EC2 (if running on EC2),
2. Loaded from the Shared Credentials File (`~/.aws/credentials`),
3. Loaded from environment variables,
4. Hardcoded in your application

We do not recommend that you hard-code your AWS credentials in your application. Using Shared Credentials File is a simple alternative to hard coding credentials.

See [credentials](Getting-Started-Credentials) for more information about setting up and using specific credential types.

#### Default Credentials Selection Order

By the default the SDK will use an chain of credential providers using the first provider in the chain which returns credentials without error. The order the credentials are selected is:

1. Loaded from environment variables,
2. Loaded from the shared credentials file (`~/.aws/credentials`),
3. Loaded from IAM roles for Amazon EC2 (if running on EC2)

### Setting the Region

The AWS SDK for Go does not select the region by default. You can choose a region similarly to setting credentials either by setting the environment variable `AWS_REGION` or setting Region directly:

```go
defaults.DefaultConfig.Region = aws.String("us-west-2")
```

## Configuring a Proxy

If you cannot connect to the internet directly, Go's net/http Client provides configuration for specifying the proxy the SDK will use. See Go's net/http [RoundTripper](http://golang.org/pkg/net/http/#RoundTripper) for information how to configure the net/http Client to connect through a proxy.

## Service-Specific Configuration

Occasionally, you might want to apply configuration only to one service. For instance, you want to use multiple EC2 clients in different regions. You can do this by passing configuration data directly to the service client constructor:

```go
ec2Svc := ec2.New(sess, &aws.Config{Region: aws.String("ap-southeast-2"), MaxRetries: aws.Int(15)})
```

## Immutable Configuration Data

Session configuration changes apply to service clients created after the configuration chagnes. All service clients will take a copy of the session's `aws.Config` and `request.Handlers` values. This means that any future updates to the session's `aws.Config` or `request.Handlers` will *not* apply to service clients already created. These service clients would need to be manually updated with the new configuration, or recreated.

