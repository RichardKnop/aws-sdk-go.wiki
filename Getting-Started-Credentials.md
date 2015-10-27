# Using Credentials

## Built In Credentials Providers

The SDK currently has four common credential retrieval methods built in. IAM Roles for EC2 Instances, Shared Credentials File, Environment Variables, or Static Credentials. Additional custom methods of retrieving credentials can also added with the `credentials.Provider` interface.

### From IAM Roles for EC2 Instances

If you are running your application on Amazon EC2, you can leverage EC2's [IAM roles](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) functionality in order to have credentials automatically provided to the instance.

If you have configured your instance to use IAM roles, the SDK will automatically select these credentials for use in your application, and you do not need to manually provide credentials in any other format.

### From the Shared Credentials File (`~/.aws/credentials`)

By default, the SDK will automatically search the shared credentials file for credentials when loading. If you use this file for other SDKs and tools (like the CLI), you do not need to take any extra steps to configure credentials in the SDK.

You may configure credentials for multiple access keys in the same shared configuration file using *profiles*. This is discussed in the last part of this section.

***Note*** The Shared Credentials file (`~/.aws/credentials`) is different than the AWS CLI Config file (`~/aws/config`). The SDK does not support the AWS CLI's Config file.

#### Creating the Shared Credentials File

If you do not already have a shared credentials file, you can create one in your home directory, specifically inside of `~/.aws/credentials`. Create and open the file, and add the following text, filling in the `<YOUR_ACCESS_KEY_ID>` and `<YOUR_SECRET_ACCESS_KEY>` values:

```ini
[default]
aws_access_key_id = <YOUR_ACCESS_KEY_ID>
aws_secret_access_key = <YOUR_SECRET_ACCESS_KEY>
```

The `[default]` heading defines credentials for the "default" profile. You can define credentials for other profiles too. This is discussed in the next section.

Once this file is saved, the SDK will load these credentials without any extra configuration.

The environment variable `AWS_SHARED_CREDENTIALS_FILE` can be used to change the filepath the SDK uses to read the shared credentials file. If `AWS_SHARED_CREDENTIALS_FILE` is not specified the SDK will use the default location of `$HOME/.aws/credentials` on OSX and Linux and `%USERPROFILE%/.aws/credentials` on Windows. 

#### Using Profiles with the SDK

It is possible to have credential information for multiple access keys in the same shared configuration file. You can make use of different credentials through the use of "profiles". Each profile maps to a set of credentials. For example, multiple profiles could be configured like so:

```ini
[default] ; the default profile
aws_access_key_id = ...
aws_secret_access_key = ...

[personal-account] ; my "personal-account" profile
aws_access_key_id = ...
aws_secret_access_key = ...

[work-stuff] ; work profile
aws_access_key_id = ...
aws_secret_access_key = ...
```

By default, the SDK checks the `AWS_PROFILE` environment variable for the profile name to use. If no `AWS_PROFILE` variable is set in your environment, the SDK will use the "default" profile.

In the above case, we could use `AWS_PROFILE=work-stuff` to load our work credentials when using the SDK. If we had an application `application` that used the SDK, we could run it with those credentials by typing:

```sh
$ AWS_PROFILE=work-stuff application
```

It is also possible to explicitly select the profile using the SDK, either by setting `os.Setenv("AWS_PROFILE", profile)` prior to using the SDK, or by selecting the credential provider manually:

```go
sess := session.New(&aws.Config{Credentials: credentials.NewSharedCredentials("", profile)})
```

### From Environment Variables

By default, the SDK will automatically detect AWS credentials set in your environment and use them for requests. This means that if you properly set your environment variables, you do not need to manage credentials in your application at all.

The keys that the SDK looks for are as follows:

```plain
AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN (optional)
```

Alternately, the SDK can accept the `AMAZON_` prefix instead:

```plain
AMAZON_ACCESS_KEY_ID, AMAZON_SECRET_ACCESS_KEY, AMAZON_SESSION_TOKEN (optional)
```

### From Hard-Coded In The Application

**We recommend you __NOT__ hard-code credentials inside an application. Use this method only for small personal scripts or for testing purposes.**

You can hard-code credentials by passing the credential information to the configuration object using:

```go
sess := session.New(&aws.Config{Credentials: credentials.NewStaticCredentials("akid", "secret", "")})
```

## Adding Your Own Credentials Providers

The SDK's aws/credentials package has an easy method of building `credentials.Provider` to retrieve our application's credentials in a custom way. A custom Provider need to satisfy the `credentials.Provider` interface.

```go
type Provider interface {
    // Refresh returns nil error if it successfully retrieved the value.
    // Error is returned if the value were not obtainable, or empty.
    Retrieve() (Value, error)

    // IsExpired returns if the credentials are no longer valid, and need
    // to be retrieved.
    IsExpired() bool
}
```

To use a custom Provider use `credentials.NewCredentials()` with the custom Provider as the input parameter. The returned `*credentials.Credentials` object can then be set to the `Credentials` `aws.Config` field.

```go
p := &MyProvider{}
creds := credentials.NewCredentials(p)
sess := session.New(&aws.Config{Credentials: credentials.NewCredentials(p)})
```

