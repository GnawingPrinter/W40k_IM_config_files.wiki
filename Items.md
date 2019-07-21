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