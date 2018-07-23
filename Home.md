This project defines a **System API** for retrieving data from the New York Times' API, to look up articles for a given search term, and return them in a pre-defined data format.

It is intended to be run on the MuleSoft Anypoint CloudHub environment. The *code* doesn't require CloudHub deployment, but the `POM` and `Jenkinsfile` are set up to deploy there.

## Jenkins Requirements

This project includes a `Jenkinsfile` that requires the following credentials to be set up in Jenkins:

|Credential|Type|Description|
|---|---|---|
|`${ENV}.cloudhub.credentials`|Username/Password|Credentials for logging into CloudHub, for the deployment. `ENV` Must be defined in Jenkins, too.|
|`${ENV}.nytapi.key`|Secret Text|The Key to be used when calling the NYT API|