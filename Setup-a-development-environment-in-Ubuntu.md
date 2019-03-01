# Create a Development environment for Thecore

Thecore is based on Ruby on Rails, with some choices made in order to simplify some procedures.  
The following commands, based on an **Ubuntu** environment, enables the developer to develop for _Thecore_.

## Install all prerequisites for Thecore applications

### Node, NVM, AVN

### Ubuntu Packages

```shell
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update
sudo apt install gnupg2 git-core build-essential postgresql postgresql-contrib libpq-dev libcurl4-gnutls-dev yarn
```

## Install RVM (Ruby Version Manager)

```text
gpg2 --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
source ~/.rvm/scripts/rvm
rvm install 2.4
gem install bundler --no-ri --no-rdoc
gem install rails --no-ri --no-rdoc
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

## Private repos

If you plan on working with private gem repositories, please follow \[\[Configure Bancolini’s private gem repository on your Computer\]\].

That’s it! You can now start \[\[Developing a Thecore application\]\] by following direction in the relevant wiki page
