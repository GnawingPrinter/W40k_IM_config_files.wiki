Items exist with different rarities, in order: common, uncommon, rare1, rare2 (=artificer), godlike (=Relic), ancient (=Ancient Relic), biggodlike (=Archeotech), morality. The terms in parentheses are the names as displayed in the english version of the game, but i'll be using the names from the game files.

Items have fixed stats and somewhat random enchants.

Stats are the fixed stats(!) attached to the item type, like psyker armors having allres and dmg reduction or signums having +dmg or neural implants having supression resistance. This stats amounts are somewhat random but increase with item level.

Enchants are the random things rolled on top of that, and items rarer than godlike have a main enchantment, displayed with an orange text ingame. An at least godlike item has 1 main enchant, and 2 to 4 random other enchants, with their stats increasing by level. Different item rarities behave differently:

rarity | item | reroallability | main enchant pool
---|--- | --- | ---
Godlike | random item | fully modifyable | common pool
ancient | completly pre build item with predefined main and secondary enchants. | unmodifyable | ancient pool
biggodlike | hand crafted item, enchants are either (partly) set or random | except main enchant | biggodlike pool
morality | somewhat random item, sometimes with a shrinked enchant pool | ? | morality pool

Game files regarding all of this:

enchants.cfg
starts with some item group definitions, then lists all  possible enchants in this form:
```
Enchantment
{
	Name=
	ArtifactTypes=1 of {all_items, [list of item types/item groups]}
	EnchantQuality=1 of{secondary,primary,godlike,morality}
	[other props...]
}
```
Sometimes the "ArtifactTypes" field is set to an actuall set of items or item groups, sometimes it is set to "all_item". In the first case i gues its safe to assume, that the specified items can get that enchant, in the second case i guess there is some other mechanic to determin which item can get that enchant.
The EnchantQuality indicates if the enchant is a main enchant ("godlike" or "morality") or not ("primary" or "secondary"). Main enchants from ancients and biggodlike items seem to have the "godlike" type.
I dont know what the two not main implant specifiers actually mean, they seem to indicate some sort of "slot" mechanic for items, tho.




Inventoryitems.cfg lists all posible items including tarot cards, consumables and so on, and the actual items.
For each item there exist different entries, one generic one for godlike items, and a lot of specific, handcrafted, ones for the ancient,biggodlike and morality items. 
If the lists for godlike enchantments (main enchants) are final i dont know jet!
To demonstrate this here some examples from the aetherwalker armor:

Godlike:
```
aetherwalker_armour
{
    Type=psyker_armor
    Icon=Aetherwalker_Armour
    Rarity=common,uncommon,rare1,rare2,godlike
    Value=300
    Damage_reduce=low
    All_resist=high
    Skills=Psyker_armor_teleport
    Models
    {
        armor=psyker_armour_2
    }

    GodlikeEnchants=Bonus_Movement_speed_based_on_suppression,Cast_rosarius_force_field_when_stun_or_knockdown_suffered,Chance_to_cast_Fabricator_scatter_field_on_struck,Hp_regen_from_missing_hp,Movement_bonus_if_no_damage_received,Reflect_damage_based_on_missing_hp,Skill1_cost_reduction,Zeal_per_kill,Chance_to_reduce_warp_heat_cost,Damage_buff_to_next_spell,Movement_speed_after_spell_cast,Reflect_damage_based_on_warp_heat,Warp_heat_per_sec,Cooldown_reduction_after_teleport
}
```
Ancient:
```
aetherwalker_armour_a_Slow_Shock_armour
{
	Type=psyker_armor
	NameID=aetherwalker_armour
	Icon=Aetherwalker_Armour
	Rarity=ancient
	Value=300
	AncientName=Slow_Shock_armour
	Damage_reduce=low
	All_resist=high
	Skills=Psyker_armor_teleport
	Models
	{
		armor=psyker_armour_2
	}

	FixEnchants=Godlike_Slow_Shock_duration;deal_dmg;100000,Crit_chance_and_strenght_on_slow_group_major;finish_mission_hard;5,Slow_on_Hit;critical_hit;500,increased_damage_against_slow_group_enemies_major;kill_villain;5
}

aetherwalker_armour_a_Vulnerability_armour
{
	Type=psyker_armor
	NameID=aetherwalker_armour
	Icon=Aetherwalker_Armour
	Rarity=ancient
	Value=300
	AncientName=Vulnerability_armour
	Damage_reduce=low
	All_resist=high
	Skills=Psyker_armor_teleport
	Models
	{
		armor=psyker_armour_2
	}

	FixEnchants=Chance_to_give_vulnerability_on_hit;kill_critical_hit;200,Vulnerability_efficiency_bonust_major;kill_critical_hit;300,vulnerability_duration_major;kill_critical_hit;400,Critical_damage_bonus;kill_critical_hit;500
}
```
Biggodlike:
```

aetherwalker_armour_b_Big_armours_psyker_Reverse_damage_based_on_warp_heat
{
	Type=psyker_armor
	NameID=aetherwalker_armour
	Icon=Aetherwalker_Armour
	Rarity=biggodlike
	Value=300
	Damage_reduce=low
	All_resist=high
	Skills=Psyker_armor_teleport
	Models
	{
		armor=psyker_armour_2
	}

	MainEnchant=Reverse_damage_based_on_warp_heat
}

aetherwalker_armour_b_Big_armours_psyker_Zeal_on_Crit
{
	Type=psyker_armor
	NameID=aetherwalker_armour
	Icon=Aetherwalker_Armour
	Rarity=biggodlike
	Value=300
	Damage_reduce=low
	All_resist=high
	Skills=Psyker_armor_teleport
	Models
	{
		armor=psyker_armour_2
	}

	MainEnchant=Zeal_on_Crit
	PrimaryEnchants1=Crit_chance_and_strenght_on_slow_group_major,Critical_damage_bonus,critical_hit_chance_major,critical_hit_strength_major,Fear_on_Crit,HP_on_Crit,Knockback_on_Crit,Knockdown_on_Crit,Shock_on_Crit_normal,Slow_on_Crit_normal,Stun_on_Crit
}
```
Morality:
```

aetherwalker_armour_b_Blessed_Armour_BlindTank_Blessed_Armour_Blind_Plus_Dodge_on_Struck
{
	Type=psyker_armor
	NameID=aetherwalker_armour
	Icon=Aetherwalker_Armour
	Rarity=morality
	Value=300
	Damage_reduce=low
	All_resist=high
	Skills=Psyker_armor_teleport
	Models
	{
		armor=psyker_armour_2
	}

	MainEnchant=Blessed_Armour_Blind_Plus_Dodge_on_Struck
	PrimaryEnchants1=All_resist_in_threat,Damage_reduce_in_threat,damage_reduce_major,deflect_major,dodge_against_melee_major,dodge_against_ranged_major,Hp_fix_major,hp_per_hit,hp_per_hit_melee_major,hp_per_hit_ranged_and_accessory_major,melee_damage_reduce_major,ranged_damage_reduce_major,resist_all_major,supression_resistance_max_major
	SecondaryEnchants1=All_resist_in_Exposed,All_resist_in_green,All_resist_in_threat,Damage_reduce_in_Exposed,Damage_reduce_in_green,Damage_reduce_in_threat,damage_reduce_major,deflect_major,dodge_against_melee_major,dodge_against_ranged_major,Hp_fix_major,HP_on_Crit,hp_per_hit,hp_per_hit_melee_major,hp_per_hit_ranged_and_accessory_major,hp_per_kill_major,melee_damage_reduce_major,ranged_damage_reduce_major,resist_all_major,resistance_heat_major,resistance_physical_major,resistance_warp_major,Suppression_per_deflect_major,supression_resistance_max_major
}

aetherwalker_armour_b_Blessed_Armour_HPTank_Blessed_Armour_HP_on_Kill_specific
{
	Type=psyker_armor
	NameID=aetherwalker_armour
	Icon=Aetherwalker_Armour
	Rarity=morality
	Value=300
	Damage_reduce=low
	All_resist=high
	Skills=Psyker_armor_teleport
	Models
	{
		armor=psyker_armour_2
	}

	MainEnchant=Blessed_Armour_HP_on_Kill_specific
	PrimaryEnchants1=Hp_fix_major,hp_per_hit,hp_per_hit_melee_major,hp_per_hit_ranged_and_accessory_major,hp_per_kill_major,hp_regen_in_cover_major,hp_regeneration_major,Max_hp_from_survival
	PrimaryEnchants2=Allskill_cooldown_percent,hp_per_kill_major,skill1_cooldown_percent_major
	ForcedSlots=primary2
}

aetherwalker_armour_b_Blessed_Armour_HPregen_Duel_Blessed_Armour_HP_regen_Cheat
{
	Type=psyker_armor
	NameID=aetherwalker_armour
	Icon=Aetherwalker_Armour
	Rarity=morality
	Value=300
	Damage_reduce=low
	All_resist=high
	Skills=Psyker_armor_teleport
	Models
	{
		armor=psyker_armour_2
	}

	MainEnchant=Blessed_Armour_HP_regen_Cheat
	PrimaryEnchants1=Hp_fix_major,hp_per_hit,hp_per_hit_melee_major,hp_per_hit_ranged_and_accessory_major,hp_per_kill_major,hp_regen_in_cover_major,hp_regeneration_major,Max_hp_from_survival
	PrimaryEnchants2=hp_regen_in_cover_major,hp_regeneration_major
	ForcedSlots=primary1,primary2
}
```

***

Parsing those files and analyzing them ive found out:

## Enchants:

Enchants have 2 fields linking them to other concept im interessted in:
* _Artifact_Types_:
  This field is either empty, exactly "all_item" or contains a list of items/item groups. In case it lists specific items i assume it can occure on that item.
* _EnchantQuality_:
 This field is allways set and can be one of: _primary_, _secondary_, _godlike_, _morality_, _gem_. It indicates which kind of enchant it is, with _godlike_ and _morality_ beeing main enchants, _primar_ and _secondary_ beeing "normal" enchants and _gem_ beeing the effects of shards and psalms/psalmcodes


**_ArtifactTypes_** :
* _empty_:
  There are enchantments with empty _ArtifactTypes_ but then they are exactly one of those:
  * Gem enchants (with exception: _Runeword_5_4_ 
  * _godlike_ enchants for the tech adept (possibly buged)
  * morality enchants
* _all_item_:
  * There is no enchant with _ArtifactTypes_ containing _all_item_ and something else
  * All enchants with _ArtifactTypes_ = _all_item_ also have _ArtifactType_ = _godlike_ (except for Runeword_5_4 - which could be a bug)

**_EnchantQuality_:**
* _primary_/_secondary_:
  all enchants with this types have their _ArtifactTypes_ set to something else than _empty_ or _all_item_, thus to actuall items/item groups
* _godlike_: 
  all enchants with this quallity have exactly the following _ArtifactTypes_:
  * _empty_: then they are enchants for the tech adept (possibly buged)
  * _item_all_: then they are normal main enchants
* _morality_:
  all enchants with this type have another field _MoralityRequirement_ beeing either "300" or "-300", and their _ArtifactTypes_ set to empty.
* _gem_:
  all gems except _Runeword_5_4_ have an empty _ArtifactTypes_

With this we know:
* An enchant with _ArtifactTypes_ set to something else than empty and all_item (a real item/item group) is allways a primary or secondary enchant.
* Main enchants are of quality godlike or morality and usually have their _ArtifactTypes_ set to all_item in the _godlike_ case, and empty in the _morality_ case.


## Items:
Primary and Secondary enchants for a given item can be found by searching through all enchants (in the [enchantments.cfg file](https://github.com/GnawingPrinter/W40k_IM_config_files/blob/master/Artifact/Artifact_unpacked/enchantments.cfg)) with those types having either the item or a group the item belongs to (thats not "all_item") in its _ArtifactTypes_ list.

All main enchants of a given relic item can be found by searching for its entry in [inventoryitems.cfg](https://github.com/GnawingPrinter/W40k_IM_config_files/blob/master/Artifact/Artifact_unpacked/inventoryitems.cfg) (regex: ^itemName$) and looking at the godlikeenchantments list. I am confident in saying: this are exactly all the godlike enchants this item type can roll!

For Ancient/Archaotech/Morality items the process is a bit more difficult: Ancient/Archaotech/Morality items are "hand crafted" in the sense, that there is an actuall item with a name in the config file, with some of the stats for that item. 

* Ancient items:
  * _Rarity_=_ancient_
  * _FixedEnchants_ lists the enchants and their mini objectives to use them, the first entry in that list is usually the main enchant.

* Archaotech items:
  * _Rarity_=_biggodlike_
  * _MainEnchant_: lists the main enchant and is present on all Archaotech items
  * _PrimaryEnchants1_/_PrimaryEnchants2_/_SecondaryEnchants1_/_SecondaryEnchants2_: list different primary/secondary enchants, i dont jet know how exactly this works

* Morality items:
  * _Rarity_=_morality_
  * _MainEnchant_: lists the main enchant and is not present on all Morality items
  * _PrimaryEnchants1_/_PrimaryEnchants2_/_SecondaryEnchants1_/_SecondaryEnchants2_: list different primary/secondary enchants, i dont jet know how exactly this works
  * _ForcedSlots_: something about forcing slots on items i gues? Dont know jet... Distinct values in the file:
    * primary1
    * primary2
    * primary1,primary2
    * secondary1
    * secondary1,secondary2

## All Primary enchants:
```
All_resist_in_green
Allskill_cooldown_percent
Bleed_on_physical_hit
Burn_on_heat_hit
Critical_damage_bonus
Damage_alone
Damage_in_green
Damage_reduce_in_green
Execute_chance
Fear_on_Crit
Fear_on_Hit
HP_on_Crit
Heal_from_Execution
Hp_fix_major
Increase_all_heat_damage_percent_major
Increase_all_physical_damage_percent_major
Increase_all_warp_damage_percent_major
Knockback_on_Crit
Knockback_on_Hit
Knockdown_on_Crit
Minion_Damage
Minion_Damage_on_Death_Explosion_Crawler
Minion_Damage_on_Death_Explosion_Kastelan
Minion_Damage_reduce
Minion_HP
Minion_HP_per_hit
Minion_HP_per_kill
Minion_HP_regen
Minion_Heat_damage
Minion_Heat_resist
Minion_Melee_damage
Minion_Physical_damage
Minion_Physical_resist
Minion_Ranged_damage
Minion_Shield
Minion_Shield_regen
Minion_Speed
Minion_Suppression_damage
Minion_Warp_resist
Movement_speed_alone
Movement_speed_in_green
Movement_speed_in_threat
Poison_on_physical_hit
Shock_on_Crit_normal
Shock_on_Hit
Stun_on_Crit
Vulnerability_efficiency_bonust_major
Vulnerability_on_bleed
Vulnerability_on_burn
Vulnerability_on_hit_heat
Vulnerability_on_hit_physical
Vulnerability_on_hit_warp
Vulnerability_on_poison
ability_offensive_major
ability_special_major
ability_survival_major
accurate_shooting_major
all_damage_percent_major
critical_hit_chance_major
critical_hit_strength_major
damage_reduce_major
deflect_major
dodge_against_melee_major
dodge_against_ranged_major
hp_per_hit_melee_major
hp_per_hit_ranged_and_accessory_major
hp_regeneration_major
inoculator_capacity_major
inoculator_cooldown_reduction_major
melee_damage_percent_major
melee_damage_reduce_major
movement_speed_major
ranged_damage_percent_major
ranged_damage_reduce_major
resist_all_major
resistance_heat_major
resistance_physical_major
resistance_warp_major
suppression_per_hit_major
suppression_regeneration_major
supression_resistance_max_major
vulnerability_duration_major
zeal_max_major
```

## All Secondary enchants:
```
All_resist_alone
All_resist_in_Exposed
All_resist_in_threat
Avoid_knockback_knockdown
Bleed_damage
Bleeding_suppression_bonus
Burn_damage
Burning_suppression_bonus
Crit_chance_and_strenght_on_slow_group_major
Damage_after_deflect_major
Damage_from_Execution
Damage_in_Exposed
Damage_reduce_alone
Damage_reduce_in_Exposed
Damage_reduce_in_threat
Execution_duration
Fear_duration
Fear_efficiency
Max_hp_from_survival
Medium_and_elite_drops_supply_percent
Movement_speed_in_Exposed
Poison_damage
Poison_suppression_bonus
Shock_on_Bleeding
Shock_on_Burn
Shock_on_Poison
Shock_on_vulnerability
Slow_on_Bleeding
Slow_on_Burn
Slow_on_Crit_normal
Slow_on_Hit
Slow_on_Poison
Slow_on_vulnerability
Stun_after_deflect_in_melee_major
Suppression_from_Execution
Suppression_per_deflect_major
Suppression_resist_from_survival
aimed_tag_skills_damage_percent_major
ammo_capacity_bonus_major
area_and_large_area_tag_skills_damage_major
armour_breaking_and_armor_piercing_tag_skills_damage_major
assault_tag_skills_damage_major
bonus_damage_biomancy_major
bonus_damage_pyromancy_major
channeled_tag_skills_damage_percent_major
combo_and_death_cult_combo_tag_skills_damage_major
damage_bonus_in_crowd_major
damage_percent_against_bleeding_enemies_major
damage_percent_against_chaos_cultist_major
damage_percent_against_chaos_daemon_major
damage_percent_against_chaos_space_marine_major
damage_percent_against_medium_major
damage_percent_against_normal_major
damage_reduce_from_salvo_channeled_major
dot_duration_percent_major
dot_tag_skills_damage_percent_major
fleshbane_tag_skills_damage_percent_major
free_inoculator_use_major
hp_per_hit
hp_per_kill_major
hp_regen_in_cover_major
increased_damage_against_slow_group_enemies_major
inoculator_cooldown_to_zero_per_kill_major
inoculator_duration_bonus_major
inoculator_heal_percent_major
inoculator_refill_bonus_major
knockback_tag_skills_damage_percent_major
knockdown_tag_skills_uncontrollable_time_bonus_major
overheat_reduction_major
resource_cost_reduction_major
salvo_tag_skills_damage_percent_major
single_target_skills_damage_major
skill1_cooldown_percent_major
skill1_damage_percent_major
skill2_cooldown_percent_major
skill2_damage_percent_major
skill3_cooldown_percent_major
skill3_damage_percent_major
skill4_cooldown_percent_major
skill4_damage_percent_major
slow_group_duration_percent_major
slow_shock_efficiency_major
suffered_slow_stun_duration_major
suppression_damage_percent_major
suppression_per_kill_major
```