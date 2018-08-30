# FAST AND EASY CREATION OF A NEW RAILS APP COMPATIBLE WITH THECORE

Just use the template system provided by rails, it must point to the template file created by me that can reside even on the web

```shell
echo "Please enter app name:";read APPNAME;rm -rf "$APPNAME"; gem install net_dav --no-ri --no-rdoc; rails new "$APPNAME" --database --database=postgresql -m 'https://raw.githubusercontent.com/gabrieletassoni/thecore_thor_scripts/master/new_thecore_app.rb'
```