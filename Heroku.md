The intentional-walk-server is hosted on [Heroku](https://www.heroku.com/).

There are 3 different apps:

* [iwalk-test](https://dashboard.heroku.com/apps/iwalk-test)
* [iwalk-staging](https://dashboard.heroku.com/apps/iwalk-staging)
* [iwalk-prod](https://dashboard.heroku.com/apps/iwalk-prod)

And a pipeline that moves code from Development (iwalk-test) to Staging (iwalk-staging) and Production (iwalk-prod).

Francis has the keys for these deployments and can add developers with push privileges as necessary.