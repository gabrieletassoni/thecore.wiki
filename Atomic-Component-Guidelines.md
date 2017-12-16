## Self contained
Always keep in mind **The Mantra**: _if the **Atomic Component** is present, it'll do its job, otherwise, no malfunctions are allowed_. The engine must be activated simply by putting it inside a Gemfile or gemspec, if the component is present, then the functionality it provides is accessible to the RoR WebApp, if not, it simply disappears from the WebApp, not causing errors.

<a name="the-mantra"></a>So, please, repeat with me: 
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
### Turn an engine into an _Atomic Component_
#### Dependency on Thecore
Put this dependency inside your _Atomic Component_'s gemspec file: `s.add_dependency 'thecore', '~> 1.2'` 
#### Make migrations usable into main app
If your _Atomic Component_ has models, _it surely has migrations_. Thanks to **The Mantra** you already know that they must be fully contained inside the Component itself. You never ever have to _generate_ content in the main WebApp, because if you need to remove the Component, these can lead to errors on new installations of your App.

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
#### Require _Atomic Components_
Add to `lib/[component_name].rb` the requirements for the _Atomic Components_ on which it depends, thus you can at least add `require "thecore"` at the top of the file. 
#### Deal with Initialization process
Some of the libs added here, can have code that must be run after the initialization process is completed, to do so, you can add a file, in `config/initializers/` called [component_name]_after_initialize.rb with a content like:
```ruby
Rails.application.configure do
  config.after_initialize do
    # Here you can put the code you are sure it needs a fully initialized App to function
  end
end

```
Usually it's best practice to create concerns inside the `lib/` directory and reference them inside this after_initialize bit like so: `User.send(:include, UserModelConcern)`

**As a general mean, it's always better to put inside the after_initialize bit all the concerns that deal with models present in other _Atomic Components_**.

This because of **The Mantra**, and _Atomic Component_ must be **self contained**, thus, if you need to add functions to models defined in another _Atomic Component_ you are not allowed to modify that other _Atomic Component_, but you can add new functions to that, existing, model, using concerns and the after_initialize management.

#### Roles and Abilites
**Thecore** has _Authentication_ and _Authorization_ mechanisms built-in. Your _Atomic Component_ doesn't need to deal with CanCanCan directly, it can just define the Abilites needed just by this Component (Remember **The Mantra**).

You can add ROLES needed by this _Atomic Component_ inside a file in `lib/`  that could be called [component_name]_roles.rb, with a content like:
```ruby
ROLES << :administratives
ROLES << :production_managers
ROLES << :site_manager
ROLES << :drivers
ROLES << :workers
```
These ROLES are made available to the Abilites file described below.
To do so, you can use concerns (how much do I love concerns) to inject this _Atomic Component_ abilites into the WebApp ones, just create a file inside `libs/` called `abilities_[component_name]_concern.rb` with a content like this one:
```ruby
require 'active_support/concern'
module #{@name.classify}AbilitiesConcern
  extend ActiveSupport::Concern
  included do
    def #{@name}_abilities user
      if user
        # if the user is logged in, it can do certain tasks regardless his role
        if user.admin?
          # if the user is an admin, it can do a lot of things, usually
        end
        if user.has_role? :role
          # a specific role, brings specific powers
        end
      end
    end
  end
end
# include the extension
TheCoreAbilities.send(:include, #{@name.classify}AbilitiesConcern)
```
Remember to replace #{@name.classify} with something like ComponentName and #{@name} with component_name.
> Remember that all of these changes are automatically made by these [script templates](https://github.com/gabrieletassoni/thecore_thor_scripts).
### Thecorizing all the models
These steps are performed by its specific [task](https://github.com/gabrieletassoni/thecore/blob/master/lib/generators/thecore/thecorize_models/thecorize_models_generator.rb). You just have to create, using the default `rails g model` command, all the models you need.
> **it will be easier if you specify all the fields directly on the command line**
This way you need to write less code.
#### ApplicationRecord
#### Add rails_admin declaration
#### Manage Belongs To Associations
#### Manage Has Many Associations
#### Manage Has Many Through Associations
#### Manage Polymorphic Associations
### Share
Whenever you complete an _Atomic Component_, you can git it and upload to Github, don't you think?