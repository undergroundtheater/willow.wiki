## 0.1
* ~~Basic user management~~
  * ~~Account creation~~
  * ~~Email confirmation~~
* ~~Basic data management~~
  * ~~WLWMixin basics~~
  * ~~GenericTrait provided by willow.plugins.generic~~
  * ~~Simple trait management~~
  * ~~Plain character descriptions~~
  * ~~Stub Chargen~~
* ~~Bootstrap basic theme and templates~~

## 0.2
* ~~User Profile management~~
* Configurable payment support (probably just PayPal to start)
* ~~Configurable Profile model using mixins~~
* ~~Chargen expansion~~
  * ~~Simple views to create a character and set descriptions~~
* Generic plugin expansion
  * Chargen hook to "purchase" traits at creation (chargen example)
  * Character calculation XP to "start" with experience traits (configurable)
* Configuration-based vocabulary for models

## 0.3
* RESTful interface for all WLWMixin object models + User model
  * Stubs for virtual models (aggregates of Character + traits, etc)
* Refactor base views to use JSON calls whenever possible
* Add RuleSet mixin for attaching rules to plugins
  * Creates rule hooks (exceptions) for any instance
  * Includes hooks for chargen and character calculation
* Begin work on BNS' Masquerade plugin
* Begin work on BNS' Apocalypse plugin
* Generic plugin expansion
  * Add usage for RuleSet

