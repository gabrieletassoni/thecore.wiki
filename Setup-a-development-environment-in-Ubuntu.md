# Create a Development environment for Thecore or any other Ruby on Rails webapp.

Thecore is based on Ruby on Rails, with some choices made in order to simplify some procedures.  
The following commands, based on an **Ubuntu** environment, enables the developer to develop for _Thecore_.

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
npm install --global yarn # to handle JS dependencies in rails projects, may be used with --global
npm install -g avn avn-nvm avn-n # To automatically manage .node-version files in main rails container for Thecore Apps
avn setup
```

### Ubuntu Packages

```shell
sudo apt update
sudo apt install gnupg2 git-core build-essential postgresql postgresql-contrib libpq-dev libcurl4-gnutls-dev
```

## Install RVM (Ruby Version Manager)

```text
sudo apt install gnupg2
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
\curl -sSL https://get.rvm.io | bash -s stable
source ~/.rvm/scripts/rvm
echo rvm_autoupdate_flag=2 >> ~/.rvmrc
RUBY_VERSION=$(wget -qO-  https://cache.ruby-lang.org/pub/ruby/index.txt | tail -n1 | cut -f1) #Get version number of latest stable Ruby version
rvm install $RUBY_VERSION --default #Install Ruby
gem install bundler -N
gem install rails -N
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

If you plan on working with private gem repositories, you need to install them:

### Dependencies

You need to urlencode the username and password:

```text
sudo apt install gridsite-clients
```

### Setup bundle to download from private repo

Say you would use gems from https://gold.alchemic.it/gems

```text
echo "Please provide gem repo URL (i.e. gold.alchemic.it)";read REPOURL
echo "Please provide your username";read USERNAME
echo "Please provide your password";read PASS
ENCUSER=$(urlencode $USERNAME)
ENCPASS=$(urlencode %PASS)
bundle config $REPOURL $ENCUSER:$ENCPASS
```

Please note that, if the address is https://gold.alchemic.it/gems, you just need to specify gold.alchemic.it when prompted.
