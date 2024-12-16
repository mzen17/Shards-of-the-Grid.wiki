This is the guide on how to get your first build up and running.

|Environment|Version/Types|
|-----------|---------|
|Ruby|3.3.0|
|PostgreSQL client library|Any|
|OS|Windows, MacOS, Linux|

Due to the simplicity of the app, we do not maintain a docker image. If needed, contact team if a docker image is required.

## Basic Start
Install all required gems with `bundle install`.

Then, run `bundle exec rake db:migrate` to set up the database, followed by `bundle exec rails server -p 3000 -b 0.0.0.0` to run the server.

![image](https://github.com/user-attachments/assets/fcfb7641-35d7-4a12-98b9-3b100ea22a23)

After running the app try to run the tests.
`bundle exec cucumber`
`bundle exec rspec spec`

Ensure the app passes the tests before developing.

## Common Errors
### DB operations error: Need a master.key in config
This is caused by database. Please check Teams for the key and paste it into the file.

### env: ruby\r: No such file or directory
This is caused by some problems in the app/bins. Run `bundle exec rails app:update:bin` to update the binaries.

### ActionController::InvalidAuthenticityToken in Devise::SessionsController#create
This is caused by proxies in front of website (such as nginx). Add more https headers to nginx or proxy.
https://github.com/rails/rails/issues/22965

### Purchase/Transaction Error regarding null constraints
Recreate the database (rails db:drop + db:migrate) or manually delete the constraint (for Postgres, MySQL, MSSQL, etc)

### CSP Policies breaking JavaScript
Add underline-src to config file (contact team if you do this) or use importmaps to manually import the tags