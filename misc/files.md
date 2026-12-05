# Files

## Vanilla Files and Objects

### Explicit

* `common/customizable_localization/00_prison_custom_loc.txt`
  * `PrisonType`
  * `PrisonTypeModifier`
  * `PrisonTypeCell`
* `common/on_action/travel_on_actions.txt`
  * Entire file
* `common/scripted_rules/00_rules.txt`
  * `can_command_troops_now`
  * `can_be_knight`
* `common/travel/travel_options/travel_options.txt`
  * Entire file
* `common/trigger_localization/01_character_interaction_triggers.txt`
  * `currently_being_tortured`
* `events/travel_events/travel_completion_events.txt`
  * Entire file

### Implicit

* `common/scripted_effects/00_prison_effects.txt`
  * `escape_from_prison_effect`
    * => `common/scripted_effects/travl_travel_effects.txt`
      * `travl_escape_from_prison_effect`
* `common/traits/00_traits.txt` => `common/scripted_triggers/travl_event_triggers.txt`
  * Terrain expert traits used in `travl_event_is_location_terrain_expert_trigger`
