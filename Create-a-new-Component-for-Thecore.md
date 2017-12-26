Just use the template system provided by rails, it must point to the template file created by me that can reside even on the web

```shell
echo "Please enter plugin name:";read GEMNAME;rm -rf "$GEMNAME"; rails plugin new "$GEMNAME" -T --full -m 'https://raw.githubusercontent.com/gabrieletassoni/thecore_thor_scripts/master/new_thecore_plugin.rb'
```
**Must find a way to run this thecorize, in engines without dummy test folder, because it's not working.**

~~Then add all the models you need and run the generator:~~

~~rails g thecorize_plugin $(basename $(pwd)) [-g gitserver]~~

~~The -g switch is completely optional.~~

~~Replacing gitserver with the full URL to git server.~~

~~If you add other models, you can rerun the generator as many times you need.~~