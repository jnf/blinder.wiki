### Setup

#### Getting Keys

Within GitHub, you will need to create an application for your local instance.

This provides you with the `secret` and `client_id` needed to execute an Oauth request.

1. Go to [https://github.com/settings/applications](https://github.com/settings/applications), it should look like this:
![Alt text](assets/github_applications.png "Github applications")

2. Next, under Developer Applications, click the `Register new application` button and fill it out this way:
    * Application name: `blinder` (or whatever you want to call it)
    * Homepage url: `http://localhost:5000` (assuming you're using foreman, change the port if you're using a different port)
    * Authorization callback url: `http://localhost:5000` (or whatever port)

3. Save the Client ID and Client Secret that are on the next page into your `.env` file as follows:

        GITHUB_KEY=<YOUR CLIENT ID>
        GITHUB_SECRET=<YOUR SECRET>

4. Get your github id at [http://caius.github.io/github_id/](http://caius.github.io/github_id/) 

5. Create a new user in `rails console` like this:
    - `User.create uid: '<GITHUB_ID>', role: 'admin', provider:'github'`

6. (re)start foreman and you should be able to authenticate to your local app with github oauth as a blinder admin when you visit a URL that requires authorization like `http://localhost:5000/control/events`.