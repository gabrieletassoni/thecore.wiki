## Self contained
Always keep in mind **The Mantra**: _if the **Atomic Component** is present, it'll do its job, otherwise, no malfunctions are allowed_. The engine must be activated simply by putting it inside a Gemfile or gemspec, if the component is present, then the functionality it provides is accessible to the RoR WebApp, if not, it simply disappears from the WebApp, not causing errors.

So, please, repeat with me: 
> if the **Atomic Component** is present, it'll do its job, otherwise, _no malfunctions are allowed_.

***All of these Guidelines are performed by [Thecorize App Generator](https://github.com/gabrieletassoni/thecore/blob/master/lib/generators/thecore/thecorize_app/thecorize_app_generator.rb), [Thecorize Plugin Generator](https://github.com/gabrieletassoni/thecore/blob/master/lib/generators/thecore/thecorize_plugin/thecorize_plugin_generator.rb) and [Thecorize Models Generator](https://github.com/gabrieletassoni/thecore/blob/master/lib/generators/thecore/thecorize_models/thecorize_models_generator.rb)***

### RoR WebApp
It's just a container, and maust be kept as slimmer as you can, ideally just adding the _Atomic Components_ dependencies inside it's Gemfile
#### Remove index file
To be sure your application will serve the right content by removing the index file located at: `public/index.html`
#### Assets
 * Add `*= require thecore` to application.css before */
 * Add `//= require thecore to application.js` before //= require_tree .
#### Protect from Forgery
Since **Thecore** base _Component_ is focused toward security and already delves with protection from forgery in the way most suitable for all the _Atomic Components_, you can safely remove from application controller the  `protect_from_forgery with: :exception` bit.
### Dependency on Thecore
Put this dependency inside your _Atomic Component_'s gemspec file: `s.add_dependency 'thecore', '~> 1.2'` 
### Migrations
If your _Atomic Component_ has models, _it surely has migrations_. Thtanks to **The Mantra** you already know that they must be fully contained inside the Component itself. You never ever have to _generate_ content in the main WebApp, because if you need to remove the Component, these can lead to errors on new installations of your App.

In Ruby there's a way to append migrations to the main app's ones from inside the engine, so you don't have to copy them into the RoR WebApp. You can do this by adding this bit of code to the `class Engine < ::Rails::Engine` of your _Atomic Component_ (located at `lib/[component_name]/engine.rb`)
```ruby
    initializer :append_migrations do |app|
      unless app.root.to_s == root.to_s
        config.paths["db/migrate"].expanded.each do |expanded_path|
          app.config.paths["db/migrate"] << expanded_path
        end
      end
    end
```
### Share
Whenever you complete an _Atomic Component_, you can git it and upload to Github, don't you think?