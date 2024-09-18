# PRJ-566-ZAA-Team-1 WIKI

## Locating Project Credentials
Any important project credentials will be stored in `wordvision_credentials.txt` in our PRJ666 Team 1 folder

## Amazon Elastic Container Registry (ECR)

AWS ECR is a service that allows us to create public/private repositories where we can store our docker containers online; otherwise known as container registries.

For our project, we will be using a private repos in AWS ECR which has a 500MB total storage limit on the free tier.

500MB is quite small, so in order to utilize this free tier benefit, we will only use these private repos as a means to securely store our deployment images online. We will not be using these repos to store various versions of our images. If we need to deploy updated images, we must overwrite the existing images.

The downside to this is that if need to downgrade to an older version, we cannot just deploy an older version of our image from the repo. We will have to manually recreate the older image, upload that to the repo, and redeploy. This is pretty tedious, but we do what we gotta do to save money 😭.

### Manually pushing an image to the repos

Currently available repos:

```
name: wordvision
type: private
uri: 739275474951.dkr.ecr.us-east-1.amazonaws.com/wordvision
```

In order to push to a private repo, you need to accomplish the following:
- AWS CLI installed and setup
  - install AWS CLI by following this guide [https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  - Once AWS CLI is installed, run `aws configure` to configure the cli with our wordvision credentials found in our `wordvision_credentials.txt`
    ```


    ```

- docker installed and setup


