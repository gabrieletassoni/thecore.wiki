Just use the template system provided by rails, it must point to the template file created by me here on the web

```shell
source <(curl -s https://raw.githubusercontent.com/gabrieletassoni/thecore_setup_templates/master/bin/create_thecore_component)
```

## After creation

If you add other models, you can rerun the generator as many times as needed.

```shell
rails app:template LOCATION=https://raw.githubusercontent.com/gabrieletassoni/thecore_setup_templates/master/thecorize_models.rb
```

