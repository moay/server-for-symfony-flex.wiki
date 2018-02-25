Setting up the server should be quick and easy. These are the necessary steps:

1. [Download](https://github.com/moay/symfony-flex-server/releases) the project from Github (or `git clone https://github.com/moay/symfony-flex-server`)
2. Navigate to the project folder and `composer install`.
3. Open the file `config/services.yaml` and enter the url to your private recipes repo.
4. Setup the `APP_ENV` properly. This can be done in the `.env` file (create if needed) or on the hosting. Setting it to `prod` is recommended.
5. Deploy to your where the server will be hosted.
6. run `php bin/console recipes:initialize` in order to download your recipes.

That's it, you should be up and running. You might want to tweak the configuration or to setup automatic recipe updates.

Running the server locally might be interesting for testing purposes. Installing a monitoring tool (like [Sentry](https://sentry.io)) is recommended.