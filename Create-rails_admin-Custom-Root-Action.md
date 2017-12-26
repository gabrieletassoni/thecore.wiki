h1. Create rails_admin Custom Action

```shell
echo "Please enter plugin name without rails_admin_ part:";read GEMNAME;rm -rf "rails_admin_$GEMNAME"; rails plugin new "rails_admin_$GEMNAME"  -O -S -J --full -m 'https://gist.github.com/bbenezech/1621146/raw/5268788e715397bf476c83d76d335f152095e659/rails_admin_action_creator'
```

Dopo di ciò, potete thecorizare il plugin (*Hmmmm, in realtà non funziona, devo rimuovere la dipendenza da rails di questo generator (farlo diventare uno script thor toutcourt? Forse, perchè i plugin di rails_admin non hanno test env e altre amenità, quindi deve funzionare a prescindere*).

<pre>
rails g thecorize_plugin $(basename $(pwd))
</pre>

Se volete creare una action generica, non legata a un record, basta aggiungere alla <yourgemname>.rb in lib directory:

<pre>

        register_instance_option :object_level do
          false
        end
        # This ensures the action only shows up for Users
        register_instance_option :visible? do
          # visible only if authorized and if the object has a defined method
          authorized? #&& bindings[:abstract_model].model == ChosenItem && bindings[:abstract_model].model.column_names.include?("barcode")
        end
        # We want the action on members, not the Users collection
        register_instance_option :member do
          false
        end

        register_instance_option :collection do
          false
        end
        register_instance_option :root? do
          true
        end

        register_instance_option :breadcrumb_parent do
          # if root?
          #   [:dashboard]
          # elsif collection?
          #   [:index, bindings[:abstract_model]]
          # elsif member?
          #   [:show, bindings[:abstract_model], bindings[:object]]
          # end
          [nil]
        end

        register_instance_option :link_icon do
          'icon-barcode'
        end
        # You may or may not want pjax for your action
        register_instance_option :pjax? do
          true
        end
</pre>

Ovviamente per tutti sarà meglio definire un controller che risponda alle chiamate della action:

<pre>
       register_instance_option :controller do
          Proc.new do # In modo che venga valutata ogni volta che viene chiamata
            if request.xhr? # Nel caso si voglia usare anche una interazione javascript
              # Qui inizia probabilmente il tuo codice
            end
          end
        end
</pre>