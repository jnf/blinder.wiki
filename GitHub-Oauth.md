## GitHub Oauth

### Setup

#### Getting Keys
Within GitHub you will need to create an application for your local instance

This provides you with the `secret` and `client_id` needed to execute an Oauth request

1. So first find a page that looks like this in yoru settings:
![Alt text](assets/github_applications.png "Github applications")
2. Next `Register new application` and fill it out this way:
![Alt text](assets/blinder_app_config.png "Github applications")
3. export keys into your enviroment
    - `export GITHUB_KEY=<YOUR CLIENT ID>`
    - `export GITHUB_SECRET=<YOUR SECRET>`
4. Get your github id at [http://caius.github.io/github_id/](http://caius.github.io/github_id/) 
5. Create a new user in `Rails console` like this:
    - <pre> User.create uid: '<GITHUB_ID>', role: 'admin', provier:'github' </pre>