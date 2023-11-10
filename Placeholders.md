# Player Info
None? Any ideas?

# Player Party Info
`<[placeholder]:[slot]>`

Slot is 1-6

| Placeholder                                   | Return Type       |
|-----------------------------------------------|-------------------|
| <cobblemon_party_name:[slot]>                 | string            |
| <cobblemon_party_species:[slot]>              | string            |
| <cobblemon_party_species_id:[slot]>           | resource location |
| <cobblemon_party_nickname:[slot]>             | string            |
| <cobblemon_party_form:[slot]>                 | string            |
| <cobblemon_party_level:[slot]>                | int               |
| <cobblemon_party_exp:[slot]>                  | int               |
| <cobblemon_party_shiny:[slot]>                | boolean           |
| <cobblemon_party_helditem:[slot]>             | string            |
| <cobblemon_party_helditem_id:[slot]>          | resource location |
| <cobblemon_party_friendship:[slot]>           | int               |
| <cobblemon_party_ability:[slot]>              | string            |
| <cobblemon_party_nature:[slot]>               | string            |
| <cobblemon_party_gender:[slot]>               | string            |
| <cobblemon_party_caughtball:[slot]>           | string            |
| <cobblemon_party_caughtball_id:[slot]>        | resource location |
| <cobblemon_party_dmax:[slot]>                 | int               |
| <cobblemon_party_gmax:[slot]>                 | boolean           |
| <cobblemon_party_teratype:[slot]>             | string            |
| <cobblemon_party_tradable:[slot]>             | boolean           |
| <cobblemon_party_moveset:[slot]>              | list of strings   |
| <cobblemon_party_moveset:[slot]:[1-4]>        | string            |
| <cobblemon_party_stats_hp:[slot]>             | int               |
| <cobblemon_party_stats_atk:[slot]>            | int               |
| <cobblemon_party_stats_def:[slot]>            | int               |
| <cobblemon_party_stats_spa:[slot]>            | int               |
| <cobblemon_party_stats_spd:[slot]>            | int               |
| <cobblemon_party_stats_spe:[slot]>            | int               |
| <cobblemon_party_ivs_hp:[slot]>               | int               |
| <cobblemon_party_ivs_atk:[slot]>              | int               |
| <cobblemon_party_ivs_def:[slot]>              | int               |
| <cobblemon_party_ivs_spa:[slot]>              | int               |
| <cobblemon_party_ivs_spd:[slot]>              | int               |
| <cobblemon_party_ivs_spe:[slot]>              | int               |
| <cobblemon_party_ivs_total:[slot]>            | int               |
| <cobblemon_party_ivs_percent:[slot]>          | int               |
| <cobblemon_party_evs_hp:[slot]>               | int               |
| <cobblemon_party_evs_atk:[slot]>              | int               |
| <cobblemon_party_evs_def:[slot]>              | int               |
| <cobblemon_party_evs_spa:[slot]>              | int               |
| <cobblemon_party_evs_spd:[slot]>              | int               |
| <cobblemon_party_evs_spe:[slot]>              | int               |
| <cobblemon_party_evs_total:[slot]>            | int               |
| <cobblemon_party_evs_percent:[slot]>          | int               |
| <cobblemon_party_aspects:[slot]>              | list of strings   |
| <cobblemon_party_aspects:[slot]:[slot]>       | string            |
| <cobblemon_party_aspects_has:[slot]:[aspect]> | boolean           |

#### Todo:
| Placeholder                                            | Return Type            |
|--------------------------------------------------------|------------------------|
| <cobblemon_party_species:[slot]:[species_placeholder]> | depends on placeholder |
| <cobblemon_party_hiddenpower:[slot]>                   | string                 |
| <cobblemon_party_health:[slot]>                        | int                    |


# Species Info
`<[placeholder]:[species]>`

| Placeholder                                          | Return Type     |
|------------------------------------------------------| --------------- |
| <cobblemon_species_name:[species]>                   | string          |
| <cobblemon_species_id_national:[species]>            | int             |
| <cobblemon_species_types:[species]>                  | list of strings |
| <cobblemon_species_types:[species]:[1-2]>       | list of strings |
| <cobblemon_species_catchrate:[species]>              | int             |
| <cobblemon_species_abilities:[species]>              | list of strings |
| <cobblemon_species_abilities:[species]:[1-2,H]> | list of strings |
| <cobblemon_species_egggroups:[species]>              | string          |
| <cobblemon_species_maleratio:[species]>              | float           |
| <cobblemon_species_basestats_hp:[species]>           | string          |
| <cobblemon_species_basestats_atk:[species]>          | string          |
| <cobblemon_species_basestats_def:[species]>          | string          |
| <cobblemon_species_basestats_spa:[species]>          | string          |
| <cobblemon_species_basestats_spd:[species]>          | string          |
| <cobblemon_species_basestats_spe:[species]>          | string          |

#### Todo:
| Placeholder                                          | Return Type     |
|------------------------------------------------------| --------------- |
| <cobblemon_species_moves:[species]>                  | list of strings |
| <cobblemon_species_moves:[species]>                  | list of strings |
| <cobblemon_species_evolutions:[species]>             | list of strings |
| <cobblemon_species_evolutions_pre:[species]>         | string          |
| <cobblemon_species_evolutions_post:[species]>        | string          |
- drops
- forms
- spawn biomes/chances