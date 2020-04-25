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

## primary enchants:
```
ability_offensive_major
ability_special_major
ability_survival_major
accurate_shooting_major
all_damage_percent_major
All_resist_in_green
Allskill_cooldown_percent
Bleed_on_physical_hit
Burn_on_heat_hit
Critical_damage_bonus
critical_hit_chance_major
critical_hit_strength_major
Damage_alone
Damage_in_green
Damage_reduce_in_green
damage_reduce_major
deflect_major
dodge_against_melee_major
dodge_against_ranged_major
Execute_chance
Fear_on_Crit
Fear_on_Hit
Heal_from_Execution
Hp_fix_major
HP_on_Crit
hp_per_hit_melee_major
hp_per_hit_ranged_and_accessory_major
hp_regeneration_major
Increase_all_heat_damage_percent_major
Increase_all_physical_damage_percent_major
Increase_all_warp_damage_percent_major
inoculator_capacity_major
inoculator_cooldown_reduction_major
Knockback_on_Crit
Knockback_on_Hit
Knockdown_on_Crit
melee_damage_percent_major
melee_damage_reduce_major
Minion_Damage
Minion_Damage_against_Afraid
Minion_Damage_against_Bleeding
Minion_Damage_against_Burning
Minion_Damage_against_Medium
Minion_Damage_against_Normal
Minion_Damage_against_Poisoned
Minion_Damage_against_Shocked_Slowed
Minion_Damage_against_Stunned
Minion_Damage_on_Death_Explosion_Crawler
Minion_Damage_on_Death_Explosion_Kastelan
Minion_Damage_reduce
Minion_Heat_damage
Minion_Heat_resist
Minion_HP
Minion_HP_per_hit
Minion_HP_per_kill
Minion_HP_regen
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
movement_speed_major
Poison_on_physical_hit
ranged_damage_percent_major
ranged_damage_reduce_major
resist_all_major
resistance_heat_major
resistance_physical_major
resistance_warp_major
Shock_on_Crit_normal
Shock_on_Hit
Stun_on_Crit
suppression_per_hit_major
suppression_regeneration_major
supression_resistance_max_major
vulnerability_duration_major
Vulnerability_efficiency_bonust_major
Vulnerability_on_bleed
Vulnerability_on_burn
Vulnerability_on_hit_heat
Vulnerability_on_hit_physical
Vulnerability_on_hit_warp
Vulnerability_on_poison
zeal_max_major
```


## secondary enchants:
```
aimed_tag_skills_damage_percent_major
All_resist_alone
All_resist_in_Exposed
All_resist_in_threat
ammo_capacity_bonus_major
area_and_large_area_tag_skills_damage_major
armour_breaking_and_armor_piercing_tag_skills_damage_major
assault_tag_skills_damage_major
Avoid_knockback_knockdown
Bleed_damage
Bleeding_suppression_bonus
bonus_damage_biomancy_major
bonus_damage_pyromancy_major
Burn_damage
Burning_suppression_bonus
channeled_tag_skills_damage_percent_major
combo_and_death_cult_combo_tag_skills_damage_major
Crit_chance_and_strenght_on_slow_group_major
Damage_after_deflect_major
damage_bonus_in_crowd_major
Damage_from_Execution
Damage_in_Exposed
damage_percent_against_bleeding_enemies_major
damage_percent_against_chaos_cultist_major
damage_percent_against_chaos_daemon_major
damage_percent_against_chaos_space_marine_major
damage_percent_against_medium_major
damage_percent_against_normal_major
Damage_reduce_alone
damage_reduce_from_salvo_channeled_major
Damage_reduce_in_Exposed
Damage_reduce_in_threat
dot_duration_percent_major
dot_tag_skills_damage_percent_major
Execution_duration
Fear_duration
Fear_efficiency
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
Max_hp_from_survival
Medium_and_elite_drops_supply_percent
Movement_speed_in_Exposed
overheat_reduction_major
Poison_damage
Poison_suppression_bonus
resource_cost_reduction_major
salvo_tag_skills_damage_percent_major
Shock_on_Bleeding
Shock_on_Burn
Shock_on_Poison
Shock_on_vulnerability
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
Slow_on_Bleeding
Slow_on_Burn
Slow_on_Crit_normal
Slow_on_Hit
Slow_on_Poison
Slow_on_vulnerability
slow_shock_efficiency_major
Stun_after_deflect_in_melee_major
suffered_slow_stun_duration_major
suppression_damage_percent_major
Suppression_from_Execution
Suppression_per_deflect_major
suppression_per_kill_major
Suppression_resist_from_survival
```


## Relic enchants
Contains "normal" relic enchants, ancient relic enchants and archeotech enchants, see [Relic enchants with items](https://github.com/GnawingPrinter/W40k_IM_config_files/wiki/Relic-Enchants-with-items) for a more detailed list):
```
AOE_damage_bonus_to_spells
Area_damage_after_10_kills
Area_damage_when_stunned_enemy_killed
Area_large_damage_on_deadly_strike
Bleed_on_Crit
Bonus_crit_in_surprise
Bonus_damage_after_Blocking
Bonus_damage_based_on_deflect
Bonus_damage_based_on_warp_heat
Bonus_damage_in_medium_range_and_damage_penalty_over_medium_range
Bonus_damage_in_surprise
Bonus_dot_damage_long_cooldown_skills
Bonus_Movement_speed_based_on_suppression
Cast_rosarius_force_field_when_stun_or_knockdown_suffered
chance_knockback_and_slow_on_hit
Chance_to_ap_based_on_deflect
Chance_to_area_damage_based_on_warp_heat
Chance_to_area_large_damage_in_force_weapon
Chance_to_avoid_enemy_attacks_and_reflect_damage
chance_to_blind
Chance_to_cast_Fabricator_scatter_field_on_struck
Chance_to_cast_Rosarius_force_field_on_struck
Chance_to_double_damage_and_healing
chance_to_enemies_explode
Chance_to_fleshbane_based_on_deflect
Chance_to_give_vulnerability_on_hit
Chance_to_lightning_bolt_in_area
Chance_to_reduce_warp_heat_cost
chance_to_shock_enemy_in_melee_on_struck
chance_to_shock_per_hit
Chance_to_stun_after_killing
Cooldown_reduction_after_teleport
Damage_against_slowed_shocked_with_chance_to_stun
Damage_based_on_missing_hp
Damage_bonus_based_on_debuff
Damage_buff_to_next_spell
Damage_for_long_penalty_for_short_range
Damage_in_execution_bonus
Damage_reduce_based_on_debuff
Damage_reduce_based_on_warp_heat
Damage_reduce_in_Green_suppression
Deflect_bonus_after_shield_block
Double_suppression_damage_on_crit
Enemy_get_Death_Mark_on_struck
Enemy_get_Needler_Toxin_on_struck
First_attack_bonus_in_surprise
Godlike_All_resist_in_Exposed
Godlike_Assassin_dodge_cheat_in_threat
Godlike_Berserk_from_large_damage
Godlike_Berserk_from_Massacre
Godlike_Berserk_in_Exposed
Godlike_Bleed_damage
Godlike_Bleed_damage_against_Poisoned
Godlike_Bleed_duration_dot_long
Godlike_Bleed_duration_sec
Godlike_Bleed_on_Crit
Godlike_Bleeding_damage_per_Physical_vulnerability
Godlike_Bleeding_on_Physical_Hit
Godlike_Bonus_Enraged_limit
Godlike_Burn_damage
Godlike_Burn_damage_per_Heat_vulnerability
Godlike_Burn_duration
Godlike_Burn_on_Crit
Godlike_Burn_on_Heat_Hit
Godlike_Chance_to_keep_Enraged
Godlike_Cooldown_in_Berserk
Godlike_Cooldown_in_threat
Godlike_Crit_Chance_after_Struck
Godlike_Crit_Chance_Crit_Strength_per_Berserk
Godlike_Crit_Chance_from_Reserve
Godlike_Crit_Chance_per_Enraged
Godlike_Crit_Strength_per_Enraged
Godlike_Critical_damage_bonus
Godlike_Damage_after_Struck
Godlike_Damage_after_summon
Godlike_Damage_against_Afraid
Godlike_Damage_against_Bleeding
Godlike_Damage_against_Blinded
Godlike_Damage_against_Burning
Godlike_Damage_against_per_Vulnerability
Godlike_Damage_against_Poisoned
Godlike_Damage_against_Shocked_Slowed
Godlike_Damage_against_Stunned
Godlike_Damage_for_Afraid
Godlike_Damage_for_aimed_in_Focused
Godlike_Damage_for_summoned
Godlike_Damage_from_reserve
Godlike_Damage_in_Enraged
Godlike_Damage_in_Exposed
Godlike_Damage_in_Focused
Godlike_Damage_in_green
Godlike_Damage_in_threat
Godlike_Damage_on_Shield_Lost
Godlike_Damage_per_Berserk
Godlike_Damage_per_Enraged
Godlike_Damage_per_Enraged_special
Godlike_Damage_per_Minion_in_Big_Aura
Godlike_Damage_reduce_in_Berserk
Godlike_Damage_reduce_in_Exposed
Godlike_Damage_reduce_in_threat
Godlike_Damage_reduce_on_Big_Struck
Godlike_Damage_reduce_per_Kastellan_robot
Godlike_Damage_reduce_per_Minion
Godlike_Damage_reflect_on_Shield_Struck
Godlike_Datapool_per_kill
Godlike_Datapool_per_kill_on_high_reserve
Godlike_Debuff_duration_in_Exposed
Godlike_Debuff_duration_in_Focused
Godlike_Dodge_in_red
Godlike_Dot_Bleed_in_Berserk_special
Godlike_Enraged_on_Crit
Godlike_Enraged_on_kill
Godlike_Enraged_on_struck
Godlike_Execution_buff_in_Focused
Godlike_Exposed_bonus
Godlike_Fear_Aura_in_Enraged
Godlike_Fear_duration
Godlike_Fear_on_Hit_in_Focused
Godlike_Fear_on_Kill_in_Berserk
Godlike_Focused_in_green
Godlike_Focused_in_High_HP
Godlike_Focused_on_Crit_Kill
Godlike_Focused_while_channeling
Godlike_Heal_for_everyone_on_crit
Godlike_Heal_on_Crit
Godlike_Heal_on_Minion_death
Godlike_Heal_on_Shield_Struck
Godlike_Heat_Vulnerability_on_Burn
Godlike_HP_on_minion_kill
Godlike_Hp_per_hit_for_everyone
Godlike_HP_per_hit_in_Exposed
Godlike_HP_per_hit_per_Berserk
Godlike_HP_per_hit_per_Enraged
Godlike_HP_regen_per_Active_vulnerability
Godlike_HP_regen_per_Berserk
Godlike_HP_regen_percent_special
Godlike_HP_Suppression_on_Kill_in_Berserk
Godlike_Inoculator_duration_while_Shielded
Godlike_Invulnerability_on_Big_Struck
Godlike_Invulnerability_on_kill_in_Exposed
Godlike_Knockback_on_hit_against_Afraid
Godlike_Lower_suppression_damage_on_only_Shield_Struck
Godlike_Minion_damage_on_kill
Godlike_Miss_chance_for_Afraid
Godlike_Miss_Chance_for_Shock
Godlike_Movement_HP_regen_buff_on_Big_Struck
Godlike_Movement_speed_in_Berserk
Godlike_Movement_speed_in_Focused
Godlike_Movement_speed_in_green
Godlike_Movement_speed_per_Active_vulnerability
Godlike_Movement_speed_while_Shielded
Godlike_Physical_resist_in_Exposed
Godlike_Poidon_damage
Godlike_Poison_damage_against_Bleeding
Godlike_Poison_damage_per_Physical_vulnerability
Godlike_Poison_duration_dot_long
Godlike_Poison_on_Crit
Godlike_Poison_on_Physical_Hit
Godlike_Ranged_damage_per_Turret
Godlike_Reserve
Godlike_Resist_equalizer_in_Berserk
Godlike_Resource_cost_in_Focused
Godlike_Shield_HP_max
Godlike_Shield_HP_per_kill
Godlike_Shield_HP_per_resource
Godlike_Shock_Aura_in_Enraged
Godlike_Shock_on_Bleeding
Godlike_Shock_on_Burn
Godlike_Shock_on_Crit
Godlike_Shock_on_Hit
Godlike_Shock_on_hit_against_Vulnerable
Godlike_Shock_on_Hit_in_Enraged
Godlike_Shock_on_Poison
Godlike_Shock_on_Stun
Godlike_Slow_on_Bleeding
Godlike_Slow_on_Blind
Godlike_Slow_on_Burn
Godlike_Slow_on_Hit
Godlike_Slow_on_Hit_in_Enraged
Godlike_Slow_on_Poison
Godlike_Slow_Shock_duration
Godlike_Summon_cost_on_kill
Godlike_Suppression_damage_against_Afraid
Godlike_Suppression_damage_against_Bleeding
Godlike_Suppression_damage_against_Blinded
Godlike_Suppression_damage_against_Burning
Godlike_Suppression_damage_against_Poisoned
Godlike_Suppression_damage_against_Slow_Shock
Godlike_Suppression_damage_in_Enraged
Godlike_Suppression_damage_per_Berserk
Godlike_Suppression_Heal_on_Crit
Godlike_Suppression_Heal_on_Shield_Struck
Godlike_Suppression_per_hit_in_red
Godlike_Suppression_per_kill
Godlike_Suppression_per_kill_in_yellow
Godlike_Suppression_regen_in_cover
Godlike_Suppression_regen_in_Exposed
Godlike_Suppression_regen_in_yellow
Godlike_Vulnerability_duration
Godlike_Vulnerability_on_Crit
Godlike_Vulnerability_on_debuff
Godlike_Vulnerability_on_hit
Godlike_Warp_Heat_reduction_in_threat
Heal_on_Crit
Heal_on_deadly_strikes
Heal_on_kill_daemon
Hp_and_suppress_gain_per_zeal_spent
Hp_regen_based_on_adrenalin
Hp_regen_from_missing_hp
HP_regen_in_execution_bonus
MinionGodlike_Damage
MinionGodlike_Damage_from_reserve
MinionGodlike_Damage_on_Low_HP
MinionGodlike_Heat_resist
MinionGodlike_Hp_from_reserve
MinionGodlike_Knockback_immunity
MinionGodlike_Physical_resist
MinionGodlike_Slow_immunity
MinionGodlike_Stun_immunity
More_rockets_demolition_armor
More_warp_damage_on_low_life
Movement_bonus_if_no_damage_received
Movement_speed_after_spell_cast
Nova_after_deflect
Reflect_damage_based_on_missing_hp
Reflect_damage_based_on_warp_heat
Reflect_deflected_damage
Reverse_damage_based_on_warp_heat
Rosarius_force_field_on_Crit
Shock_enemies_on_struck
Shock_on_Crit
Shock_small_aura_on_kill
Skill1_cost_reduction
Slow_on_Crit
Sniper_shot_gain_dot_poison
Special_hp_and_suppression_regen
Stun_in_Yellow
Suppression_gain_and_pain_per_deflect
Surprise_duration_bonus_after_stealth
toxin_token_on_hit
Warp_heat_per_sec
Warp_heat_reduction_bonus
Zeal_on_Crit
Zeal_per_kill
```


## morality enchants:
```
Blessed_Armour_Blind_Plus_Dodge_on_Struck
Blessed_Armour_Damage_per_Enemy
Blessed_Armour_DoT_immunity
Blessed_Armour_DR_nocap
Blessed_Armour_HP_on_Kill_specific
Blessed_Armour_HP_regen_Cheat
Blessed_Armour_Invulnerability_on_Kill
Blessed_Armour_Low_Warp_Damage
Blessed_Armour_Shock_on_Struck
Blessed_Armour_Warp_tenth
Blessed_Weapon_Blind_on_Kill
Blessed_Weapon_Crit_Chance_nocap
Blessed_Weapon_Damage_Against_Crowd
Blessed_Weapon_Damage_Against_Demons
Blessed_Weapon_Damage_Against_Types
Blessed_Weapon_Heat_and_Burn
Blessed_Weapon_Instagib
Blessed_Weapon_Low_HP_Buff
Blessed_Weapon_Shock_on_Kill
Blessed_Weapon_Surprise_Buff
Demonic_Armour_Buff_from_Warp
Demonic_Armour_Damage_after_stuck
Demonic_Armour_Damage_from_Bleed_DoT
Demonic_Armour_Dodge_on_Dodge
Demonic_Armour_Flee_on_Death
Demonic_Armour_Heal_from_Poison_DoT
Demonic_Armour_HP_Regen
Demonic_Armour_Low_HP_DR
Demonic_Armour_Stealth_cheat
Demonic_Weapon_Bleed_DoT_On_Hit
Demonic_Weapon_Buff_on_Multikill
Demonic_Weapon_Damage_on_Kill
Demonic_Weapon_Halucination_On_Hit
Demonic_Weapon_Poison_DoT_On_Hit
Demonic_Weapon_Slow_on_Kill
Demonic_Weapon_Spawn_Nurgling_On_Kill
Demonic_Weapon_Temporary_Cellrot_On_Hit
Demonic_Weapon_Warp_damage
Demonic_Weapon_Warpheat_level_damage
```