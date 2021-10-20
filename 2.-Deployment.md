# Deployment Flow

To deploy the application:

1. Clone the application to the hosting/server.

   `git clone git@github.com:mlab817/ipms.git`

2. Install dependencies.

   `composer install`

3. Copy `.env.example` and rename to `.env`. This will store your app configuration data.

   1. Generate the application encryption key.
      
      `php artisan key:generate`

   2. Set the application name `APP_NAME` to `PIPS`

   3. Set the `APP_ENV` into `production`
   
   4. Set the application debug `APP_DEBUG` to `false`

   5. Set the `APP_URL` to your app's base url

   6. Configure the `DB_CONNECTION`. Available values are `sqlite`, `mysql`, `pgsql`, and `sqlsrv` Default is mysql and input the configuration:

      - DB_HOST=
      - DB_PORT=
      - DB_DATABASE=
      - DB_USERNAME=
      - DB_PASSWORD=

   7. (optional) If you can run asynchronous commands (i.e. scheduler), you may set to `QUEUE_CONNECTION` to `queue`. Otherwise, you may use the default `sync`. Note that this may cause longer wait times esp. for functions that require sending emails to users.

   8. **Important**: Set the mail configuration based on the server values: 

      - MAIL_MAILER=smtp
      - MAIL_HOST=mailhog
      - MAIL_PORT=1025
      - MAIL_USERNAME=null
      - MAIL_PASSWORD=null
      - MAIL_ENCRYPTION=null
      - MAIL_FROM_ADDRESS=null
      - MAIL_FROM_NAME="${APP_NAME}"

   9. Configure GMail credentials for GMail login which you can obtain from [Google Developer Console](https://console.cloud.google.com/apis/credentials):

      - GOOGLE_CLIENT_ID=
      - GOOGLE_CLIENT_SECRET=
      - GOOGLE_REDIRECT_URI=
      
      Don't forget to set `ALLOW_GOOGLE_LOGIN=true` to activate this feature.

   10. Other important configurations include:

      - IPMS_EMAIL=ipd@da.gov.ph
      - IPMS_CONTACT_INFO="02-8920-9116"

   11. The config `ALLOW_MULTIPLE_LOGIN` will allow users to login to multiple devices. Otherwise, users will be logged out if they login to another device.

4. Once you have configured the `.env file`. Load the database.

   `php artisan db:load`

5. Finally, run the following to cache everything and make the app load faster.

    `php artisan optimize`

# Generating css/js

The css and js are best generated from local computer. To do this:

1. Run `npm i` or `yarn`.

2. Run `npm run production` or `yarn production`.

This will generate the `css/app.css` and `js/app.js` files which will be served in the application.






