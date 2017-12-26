Just use the template system provided by rails, it must point to the template file created by me that can reside even on the web

```shell
echo "Please enter plugin name:";read GEMNAME;rm -rf "$GEMNAME"; rails plugin new "$GEMNAME" --full -m 'https://raw.githubusercontent.com/gabrieletassoni/thecore_thor_scripts/master/new_thecore_plugin.rb'
```

h2. After creation

Then add all the models you need and run the generator:

```shell
rails g thecore:thecorize_models $(basename $(pwd)) [-g gitserver]
```

The -g switch is completely optional.

Replacing gitserver with the full URL to git server.

If you add other models, you can rerun the generator as many times you need.