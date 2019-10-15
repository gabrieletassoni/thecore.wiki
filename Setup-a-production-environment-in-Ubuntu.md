## Install all prerequisites for Thecore applications

### Node, NVM, AVN

Sources: 
* [NVM Github](https://github.com/creationix/nvm#installation-and-update)
* [AVN Github](https://github.com/wbyoung/avn)

```shell
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
source ~/.bashrc
nvm ls-remote --lts|grep Latest # To list all available LTS node releases
nvm install --lts
npm install --global yarn # to handle JS dependencies in rails projects
npm install -g avn avn-nvm avn-n # To automatically manage .node-version files in main rails container for Thecore Apps
avn setup
```

### Ubuntu Packages

```shell
sudo apt update
sudo apt install gnupg2 apache2 git-core build-essential postgresql postgresql-contrib libpq-dev libcurl4-gnutls-dev gridsite-clients

```
## Install RVM (Ruby Version Manager)

```text
gpg2 --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
\curl -sSL https://get.rvm.io | bash -s stable --rails
source .rvm/scripts/rvm
```

## Configurazione di Postgres

I feel that’s better to use postgresql with **md5** authentication instead of **peer**. Peer uses your current ubuntu logged in user as a privileged user, but only on a database that must be called exactly the same as the current user’s username. As you can understand, this looks a bit restrictive. MD5 authentication allows you to create any number of users and databases, namely one for each Thecore project, for example.

As a first step you have to change the authentication method configured for the current postgresql instance, this regex replaces peer authentication with md5 one, only on the line dedicated to local operations for normal users.

```text
sudo sed -r -i 's/^(local\s+all\s+all\s+)peer$/\1md5/gm' /etc/postgresql/*/main/pg_hba.conf
```

After that, please restart the server:

```text
sudo service postgresql restart
```

## Install Passenger as a bridge between Rails and Apache

```text
gem install passenger -N
passenger-install-apache2-module
```

At the end of the compilation, the script will ask to add some text to the apache2 configuration, **please remember to copy and paste those lines of text somewhere, in order to save them for later use**.

And paste them inside the text suggested by passenger installer, something along the lines of (**please change accordingly**):

```text
cat <<EOM | sudo tee /etc/apache2/conf-available/passenger.conf
   LoadModule passenger_module /usr/local/rvm/gems/ruby-2.5.1/gems/passenger-5.3.4/buildout/apache2/mod_passenger.so
   <IfModule mod_passenger.c>
     PassengerRoot /usr/local/rvm/gems/ruby-2.5.1/gems/passenger-5.3.4
     PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.5.1/wrappers/ruby
   </IfModule>
EOM
```

And as a last step, please enable passenger and reload Apache

```text
sudo a2enconf passenger
sudo service apache2 reload
```

## Create a directory to hold Thecore App configs

In order to keep the Apache configuration more easily readable, remove default site config:

```text
sudo a2dissite 000-default
```

And restart Apache:

```text
sudo service apache2 reload
```

## Log File Rotation

Log rotation is important since a lot of data is written into logfiles, without rotation, the disk would fill.

```text
cat <<EOM | sudo tee /etc/logrotate.d/thecore-apps
/home/administrator/www/rails/*/log/*.log {
  su ubuntu ubuntu
  daily
  missingok
  rotate 7
  compress
  delaycompress
  notifempty
  copytruncate
}
EOM
```

You can test it issuing:

```text
sudo logrotate --force /etc/logrotate.d/thecore-apps
```

Now your system is ready to install a Thecore App in production.
