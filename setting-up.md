# Setting Up

<abstract>Get the latest AWS SDK for Go and the credentials required to use the SDK.</abstract>

The AWS SDK for Go requires Go 1.5 or later. You can view your current version of Go by running the `go version` command. For information about installing or upgrading your version of Go, see [https://golang.org/doc/install](https://golang.org/doc/install).

To install the SDK and its dependencies, run the following Go command:

```bsh
go get -u github.com/aws/aws-sdk-go/...
```

If you set the [Go vendor experiment](https://github.com/aws/aws-sdk-go#installing) environment variable to `1`, you can use the following command to get the SDK. The SDK's runtime dependancies are vendored in the `vendor/` folder.

```bsh
go get -u github.com/aws/aws-sdk-go
```

## Get AWS Credentials

The AWS SDK for Go requires AWS access keys to sign requests you send to AWS. This is how AWS authenticates your requests. AWS access keys consist of an access key ID and a secret access key.

Depending on the scenario, you can create IAM users to generate long-term access keys or IAM roles to generate temporary access keys. For more information about how and when to generate access keys, and which type to use for your scenario, see [Best Practices for Managing AWS Access Keys](http://docs.aws.amazon.com/general/latest/gr/aws-access-keys-best-practices.html).

To set up your credentials for use with the AWS SDK for Go, see [SDK Configuration](configuring-sdk).

## Packages

After you have installed the SDK, you import AWS packages into your Go applications to use the SDK, as shown in the following example:

```go
import "github.com/aws/aws-sdk-go/service/s3"
```

For more information about the packages provided by the AWS SDK for Go, see the list of [packages](http://docs.aws.amazon.com/sdk-for-go/api/service.html) in the *AWS SDK for Go API Reference*.