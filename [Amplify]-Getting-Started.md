# Getting Started

## Programmatic Creation

- Deploy the CDK Amplify stack after changing needed config values
   - `npx cdk deploy`
- Get the App ID from the output of the above
- Run the `init-amplify.ts` script in `scripts/` to initialize a backend. You will need to pass in an App ID and a AWS profile name you setup via the AWS CLI.
- Run the `add-auth-amplify.ts` script in `scripts/` to add auth to the backend. You will need to pass in a AWS profile name.

## Manual Creation

### Initialization
1. `npm install -g @amplify/cli`
1. `rm -rf amplify`
1. `amplify init`
1. Enter the name you want for the project
1. Select `No` to use the default/above configuration
1. Fill in the name and environment (usually called `dev` or `prod` for environment)
1. Default Editor: `VS Code`
1. App type: `javascript`
1. JS framework: `react`
1. Source directory path: `frontend/src`
1. Distribution Directory Path: `frontend/build`
1. Build command: just select default
1. Start command: just select default
1. Auth method: Choose based on preference. If you don't have an IAM User or AWS profile setup for this already, it will take you through doing that.'

### Adding Auth
1. `amplify add auth`
1. Use Default configuration
1. Users sign in: email or username (your choice)
1. Configure advanced? - Yes
1. Attributes for signing up: - Name, Email, Username (also your choice)
1. Following capabilities? No
1. `amplify push`

### Adding the Frontend
- In generated app from Amplify console, go to "Hosting Environments"
- Connect to GH repository desired
- Select the Fullstack deployment option checkbox
- Select checkbox for monorepo
- Enter **frontend** as directory for monorepo
- Select "dev" as backend environment or whatever you inputted above.
- Once it's setup, go to the sidebar and select "Build Settings"

Enter this:
```
version: "1.0"
applications:
  - appRoot: test-app/frontend
    backend:
      phases:
        build:
          commands:
            - "# Execute Amplify CLI with the helper script"
            - echo "Amplify PUSH"
            - amplifyPush --simple
    frontend:
      phases:
        preBuild:
          commands:
            - npm ci --ignore-scripts --prefix=../
            - npm ci --ignore-scripts --prefix=../shared
            - npm run build --prefix=../shared
            - npm ci --ignore-scripts
        build:
          commands:
            - npm run build
      artifacts:
        baseDirectory: build
        files:
          - "**/*"
      cache:
        paths:
          - node_modules/**/*
```

# Pulling from Existing
Refer to [this README section](https://github.com/hack4impact-calpoly/general-vms/tree/main/test-app#setting-up-amplify).