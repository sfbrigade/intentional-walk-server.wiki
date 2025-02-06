The intentional-walk-server is hosted on [Heroku](https://www.heroku.com/).

There are 3 different apps:

* [iwalk-test](https://dashboard.heroku.com/apps/iwalk-test)
* [iwalk-staging](https://dashboard.heroku.com/apps/iwalk-staging)
* [iwalk-prod](https://dashboard.heroku.com/apps/iwalk-prod)

And a pipeline that moves code from Development (iwalk-test) to Staging (iwalk-staging) and Production (iwalk-prod).

Francis has the keys for these deployments and can add developers with push privileges as necessary.

## Deployment

1. To be able to make deployments to the different environments above, sign up for a free Heroku account: https://signup.heroku.com/

   Share your email address that you used to register your account with Francis or another admin. You will receive an email from Heroku when your account has been granted collaborator access.

2. Install the Heroku command line tools: https://devcenter.heroku.com/articles/heroku-cli

3. Authenticate the command line tools in a shell:

   ```
   $ heroku login
   ```

   Follow the prompts to log in to your account in a browser, which will then automatically authenticate the CLI.

4. Add the Heroku git remotes to your repo. In a shell, cd to your clone of the intentional-walk-server project. Then:

   ```
   $ git remote add test https://git.heroku.com/iwalk-test.git
   ```

   If you need access to staging or prod, substitute `test` with `staging` or `prod` as needed.

5. To trigger a deploy, push from your repository to the corresponding Heroku repository. Make sure your master branch is up to date with the latest from origin first.:

   ```
   $ git push test master
   ```

   You will see output showing the progress of the deployment.

6. To promote the build from test to staging on the command line:

   ```
   $ heroku pipelines:promote -r test
   ```

   Otherwise, you can also do this from the Heroku Dashboard web interface.