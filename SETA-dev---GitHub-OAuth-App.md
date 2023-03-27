
## Create GitHub OAuth App for Seta development
Login into your GitHub account and visit [GitHub Developers page](https://github.com/settings/developers).

Follow instructions at [Creating an OAuth App](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app) with the these entries for your new Seta app for development:
* In "Homepage URL", type _http://localhost/seta-ui_
* In "Authorization callback URL", type the callback URL: _http://localhost/login/callback/github_

After registering this OAuth application, go to this new application page on GitHub website (you can find it at any time at [GitHub Developers page](https://github.com/settings/developers)) and generate a new client secret - store this value in a secure location.

Fill in the environment variables within the file _.env.dev_ from _seta-compose_ folder:
* set **GITHUB_CLIENT_ID** variable with the value of **Client ID** 
* set **GITHUB_CLIENT_SECRET** variable with the value of the generated client secret.

Next time running `./dev-up.sh seta-ui` in the _seta-compose_ folder, these environmental variables will be set for the 'ui' container and ready to use in the Seta web application for GitHub authentication.

