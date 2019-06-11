# Thecore

* DEV: [Create a Thecore App](Create-a-Thecore-based-RoR-app)
* DEV: [Create a Thecore Component](Create-a-new-Component-for-Thecore)
* DEV: [Auto Complete Associations](Auto-Complete-Associations)
* PROD: [Install a thecore based application in production on Apache](install-thecore-based-application-in-production-on-Apache)

# Environments

* [Setup a development environment in Ubuntu](Setup-a-development-environment-in-Ubuntu)
* [Setup a production environment in Ubuntu](Setup-a-production-environment-in-Ubuntu)

# Useful Articles
 * [rails_admin Notes](rails_admin-Notes)
 * [Useful Commands](Useful-Commands)

# Advanced (Things only useful for developers)

* [Modify RoR WebApp](Atomic-Component-Guidelines#ror-webapp)
	* [Remove index file](Atomic-Component-Guidelines#remove-index-file)
	* [Manage Assets](Atomic-Component-Guidelines#assets)
	* [Deal with Security](Atomic-Component-Guidelines#protect-from-forgery)
* [Atomic Components Guidelines](Atomic_Component_Guidelines) (If you like to know what that template file does):
	* [Self Contained](Atomic-Component-Guidelines#self-contained)
		* [The Mantra](Atomic-Component-Guidelines#self-contained) 
	* [Turn an Engine into an Atomic Component](Atomic-Component-Guidelines#turn-an-engine-into-an-atomic-component)
		* [Manage dependencies](Atomic-Component-Guidelines#dependency-on-thecore)
		* [Make migrations usable into main app](Atomic-Component-Guidelines#make-migrations-usable-into-main-app)
		* [Require Atomic Components](Atomic-Component-Guidelines#require-atomic-components)
		* [Deal with Initialization process](Atomic-Component-Guidelines#deal-with-initialization-process)
		* [Roles and Abilites](Atomic-Component-Guidelines#roles-and-abilities)
		* [Thecorize all the models in this Atomic Component](Atomic-Component-Guidelines#thecorizing-all-the-models)
			* [ApplicationRecord](https://github.com/gabrieletassoni/thecore/wiki/Atomic-Component-Guidelines#applicationrecord)
			* [Add rails_admin declaration](https://github.com/gabrieletassoni/thecore/wiki/Atomic-Component-Guidelines#add-rails_admin-declaration)
			* [Manage Belongs To Associations](https://github.com/gabrieletassoni/thecore/wiki/Atomic-Component-Guidelines#manage-belongs-to-associations)
			* [Manage Has Many Associations](https://github.com/gabrieletassoni/thecore/wiki/Atomic-Component-Guidelines#manage-has-many-associations)
			* [Manage Has Many Through Associations](https://github.com/gabrieletassoni/thecore/wiki/Atomic-Component-Guidelines#manage-has-many-through-associations)
			* [Manage Polymorphic Associations](https://github.com/gabrieletassoni/thecore/wiki/Atomic-Component-Guidelines#manage-polymorphic-associations)