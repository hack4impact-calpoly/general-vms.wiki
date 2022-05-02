1. Clone from `main` branch
1. `cd test-app`
1. `npm install -g @aws-amplify/cli`
1. [AWS CLI Installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) - follow directions
1. `aws configure --profile general-vms`
1. If you don't have AWS credentials (access key), you'll need to ask for them
1. Enter your given access keys and `us-west-1` for the region and `json` for the output format
1. Now in the test-app directory, run 
```
`amplify pull \
            --appId d294svmw4up5wq \
            --envName dev \
            --providers '{
              "awscloudformation":{
                "configLevel":"project",
                "useProfile":true,
                "profileName":"general-vms",
                "region":"us-west-1"
              }
            }'`
```
1. Select AWS Profile and then `general-vms` when prompted about auth

**If everything worked, you should see an `aws-exports.js` file in the `frontend/src` directory**