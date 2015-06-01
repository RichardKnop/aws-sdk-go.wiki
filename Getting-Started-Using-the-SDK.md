# Using the SDK

## Installing with Go

The preferred way to retrieve the latest version of the SDK is using `go get` to download the SDK locally. Simply type the following into a terminal window to install the SDK, and its dependencies:

```sh
go get -u github.com/awslabs/aws-sdk-go/...
```

## Importing the SDK

After you have installed the SDK, you can require the AWS package in your Go application. For example, to import the service S3 into your application use:

```go
import "github.com/awslabs/aws-sdk-go/service/s3"
```

## Next Steps

Now that you have installed and loaded the SDK, continue on to learn how to configure and use the SDK to make requests to API operations on services.

* [Configuring the SDK](Getting-Started-Configuration)
* [Credentials](Getting-Started-Credentials)
* [Services](Getting-Started-Services)
* [Making Requests](Getting-Started-Making-Requests)
* [Error Handling](Getting-Started-Error-Handling)
* [Common Examples](Getting-Started-Common-Examples)
