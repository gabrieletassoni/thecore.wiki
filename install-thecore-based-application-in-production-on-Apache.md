Optional: maybe you need to go inside a container in which this application is installed:

```shell
while [[ $CONTAINERNAME == '' ]]
do
    read -p "Please enter container name to open: " CONTAINERNAME
done 

lxc exec "$CONTAINERNAME" -- sudo -i -u ubuntu
```
# AUTOMATIC MODE

## Download and run the installer

```shell
bash <(curl -s https://raw.githubusercontent.com/gabrieletassoni/thecore_setup_templates/master/bin/install_in_production)
```

# MANUAL MODE

This is a bit harder, since you must know a bit about shell

## Ask for app name

```shell
while [[ $APPNAME == '' ]]
do
    read -p "Please enter this WebApp name: " APPNAME
done 

```

## Download the main app

```shell
while [[ $GITURL == '' ]]
do
    read -p "Please provide the git server domain (i.e. www.taris.it): " GITURL
done 

mkdir -p ~/www/rails
cd ~/www/rails/
git clone "https://$GITURL/git/$APPNAME.git"
cd "$APPNAME"
```

## Create Postgresql database for current project

As a side note, I recommend you to use the same name you used for your application as the database name, username and password.

```shell
sudo -u postgres -- psql -c "CREATE USER $APPNAME WITH PASSWORD '$APPNAME';"
sudo -u postgres -- createdb "$APPNAME"
sudo -u postgres -- psql -c "grant all privileges on database $APPNAME to $APPNAME"
```

This creates the user, asking twice for the password, then creates the production db, granting privileged permissions on it.

### Configure the webapp database

```shell
cat <<EOM | tee config/database.yml
production:
  adapter: postgresql
  encoding: unicode
  # For details on connection pooling, see Rails configuration guide
  # http://guides.rubyonrails.org/configuring.html#database-pooling
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  database: $APPNAME
  username: $APPNAME
  password: $APPNAME
EOM
```

## gem repository

Please be sure that the Gem Repository is installed:

```shell
while [[ $GEMURL == '' ]]
do
    read -p "Please provide the gem server domain (i.e. www.taris.it): " GEMURL
done 

while [[ $USERNAME == '' ]]
do
    read -p "Please provide username for $GEMURL gems repository: " USERNAME
done 

while [[ $PASSWORD == '' ]]
do
    read -p "Please provide the password for $USERNAME: " PASSWORD
done 

CREDENTIALS="$(urlencode $USERNAME):$(urlencode $PASSWORD)"
gem sources -a "https://$CREDENTIALS@$GEMURL/gems/"
bundle config $GEMURL $CREDENTIALS
```

Take care of the username and password part, they must be separately cgi escaped or urlencoded (https://www.url-encode-decode.com/).

## Installing the App

By using bundler, all the dependencies for the App are downloaded and installed, please be sure that the _.ruby-version_ file refers to an installed ruby version, in order to automatically create the gemset specified in _.ruby-gemset_ file, this is usefult to keep applications separated.  
If needed install the ruby version required, i.e.: **rvm install ruby-2.4.1**, then cd .. and cd tracker again to trigger the auto creation of the gemset. if you feel confident enough, you can modify _.ruby-version_ file and change the version acconrdingly to one already present in the system.

The usual steps you need to perform are:

```shell
while [[ $MASTERKEY == '' ]]
do
    read -p "Please enter the master key used to create credentials.key.inc: " MASTERKEY
done

printf "$MASTERKEY" > config/master.key

bundle install
RAILS_ENV=production bundle exec rails db:migrate
RAILS_ENV=production bundle exec rails assets:precompile RAILS_RELATIVE_URL_ROOT="/$APPNAME"
```

During the bundle install command, some gems may require OS dependencies in place, for example, the tiny_tds gem requires some Microsoft dev libraries installed, so there may be the need to check in project’s Wiki which are those dependencies.

## Add config to Apache

Create a file named as the Thecore App you would like to install:

```shell
while [[ $RAILSURL == '' ]]
do
    read -p "Please provide the base url of which this app will be a subdomain (i.e. https://www.taris.it):" RAILSURL
done 

CURDIR=$(pwd)
CURRUBYVER=$(cat $CURDIR/.ruby-version)
CURGEMSET=$(cat $CURDIR/.ruby-gemset)
PASSENGERRUBY="$HOME/.rvm/gems/$CURRUBYVER@$CURGEMSET/wrappers/ruby"
cat <<EOM | sudo tee /etc/apache2/sites-available/$APPNAME.conf
<VirtualHost *:443>
    ServerName $RAILSURL
    Alias /$APPNAME $CURDIR/public
    <Location /$APPNAME>
            PassengerBaseURI /$APPNAME
            PassengerAppRoot $CURDIR
            PassengerRuby $PASSENGERRUBY
            PassengerFriendlyErrorPages on
    </Location>
    <Directory $CURDIR/public>
            RailsEnv production
            SetEnv RAILS_RELATIVE_URL_ROOT /$APPNAME
            SetEnv RAILS_URL https://$RAILSURL
            Allow from all
            Options -MultiViews
            Require all granted
    </Directory>
</VirtualHost>
EOM
```

Reload apache:

```shell
sudo a2ensite $APPNAME
sudo service apache2 restart
```