# Configuring the SDK

## The Configuration

Configuration in the SDK can be done two different ways:

1. Global configuration on `aws.DefaultConfig`, or,
2. Passing extra configuration to a service's `New(&aws.Config{...})` initialization function.

Setting global configuration with `aws.DefaultConfig` is often easier to get up and running with, but service level configuration can provide much more control over your requests. Both of these configuration mechanisms are discussed.

## Global Configuration (`aws.DefaultConfig`)

By default, you can set global configuration by updating the `aws.DefaultConfig` object with new settings. The most common settings are:

1. `Credentials` &mdash; for credential management.
2. `Region` &mdash; to set the region for requests.
3. `DisableSSL` &mdash; whether SSL is disabled or not.
4. `MaxRetries` &mdash; to control the number of retries for a request.
5. `Logger` &mdash; a io.Writer to write debug information to get logging information about service requests.

More configuration settings can be found in the [API reference documentation](https://godoc.org/github.com/awslabs/aws-sdk-go).

The only things you *need* to set in order to use the SDK are credentials and region value. Let's discuss how to do that.

### Setting AWS Credentials

**Remember, if you set your AWS credentials in the shared credentials file or via environment variables, the AWS SDK for Go will automatically detect them, and you will not need to perform any manual credential configuration in your application.**

Credentials are the most important thing you need to set when using any AWS SDK. Credentials can be set globally on the `aws.DefaultConfig` object or per service by passing the credential information to the service's Config directly.

There are a few ways to load credentials. Here they are, in order of recommendation:

1. Loaded from IAM roles for Amazon EC2 (if running on EC2),
2. Loaded from the shared credentials file (`~/.aws/credentials`),
3. Loaded from environment variables,
4. Hardcoded in your application

We do not recommend that you hard-code your AWS credentials in your application; however, it is reasonable to temporarily hard-code credential information in small personal scripts or for testing purposes.

See [credentials](Getting-Started-Credentials) for more information about setting up and using specific credential types.

##### Default Credentials Selection Order

By the default the SDK will use an chain of credential providers using the first provider in the chain which returns credentials without error. The order the credentials are selected is:

1. Loaded from environment variables,
2. Loaded from the shared credentials file (`~/.aws/credentials`),
3. Loaded from IAM roles for Amazon EC2 (if running on EC2)

### Setting the Region

The AWS SDK for Go does not select the region by default. You can choose a region similarly to setting credentials by either loading the environment `AWS_REGION` using:

```go
aws.DefaultConfig.Region = "us-west-2"
```

### Configuring a Proxy

If you cannot connect to the internet directly, Go's net/http Client provides configuration for specifying the proxy the SDK will use. See Go's net/http [RoundTripper](http://golang.org/pkg/net/http/#RoundTripper) for information how to configure the net/http Client to connect through a proxy.

## Service-Specific Configuration

Occasionally, you might want to apply configuration only to one service. For instance, you want to use multiple EC2 objects in different regions. You can do this by passing configuration data directly to the service object constructor:

```go
ec2Svc := ec2.New(&aws.Config{Region: "ap-southeast-2", MaxRetries: 15})
```

Note that the constructor takes all of the same configuration data as the `aws.Config` object described above, including credential information.

## Immutable Configuration Data

Global configuration changes apply to all requests for all *newly* created services. Any newly created service will merge the passed in aws.Config options on top of the global configuration data during initialization. This means that any future updates to the global `aws.Config` object will *not* apply to existing service objects. These services would have to be manually updated with the new configuration data, or recreated using the following command (assuming an existing `s3` service object):

```go
s3Svc := s3.New(s3Svc.Config));
```
