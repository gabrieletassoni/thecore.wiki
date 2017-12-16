## Self contained
Always keep in mind **The Mantra**: _if the **Atomic Component** is present, it'll do its job, otherwise, no malfunctions are allowed_. The engine must be activated simply by putting it inside a Gemfile or gemspec, if the component is present, then the functionality it provides is accessible to the RoR WebApp, if not, it simply disappears from the WebApp, not causing errors.

So, please, repeat with me: 
> if the **Atomic Component** is present, it'll do its job, otherwise, _no malfunctions are allowed_.

### Depends on Thecore
Put the dependency inside your _Atomic Component_'s gemspec file:
`ruby
s.add_dependency 'thecore', '~> 1.2'
` 