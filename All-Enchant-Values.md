Lets speak about the values each enchant actually can reach! For example: a signum lvl 20 can have a bonus crit chance between 2% and 3%, while one at lvl 75 can have it between 3,4% and 5%. The way this is given in the game files is like this:
```
	Values
	{
		1=0.01,0.02
		20=0.02,0.03
		100=0.04,0.06
	}
```

this is something like a list of levels with their lowest possible and highest possible roll on some specific levels. The levels between the given ones are just linearly interpolated, thus with the example from above the min and max roll of a item of lvl x with x>20 is calculated this way: 
* minroll=((0.04-0.02)/(100-20) * (x-20)) + 0.02
* maxroll=((0.06-0.03)/(100-20) * (x-20)) + 0.03

Some enchants get this values doubled if it gets rolled onto a double handed weapon, if so the enchant has the property _TwoHandedDouble_ set to "1"

Some enchants define a thing called _PriorityGroup_ that most likely defines the way the bonus coming from the enchant is added to other boni. Possible values for the vield are: _base_fix_, _base_bonus_, _bonus_fix_, _bonus_multiplier_

Following is a list of the interpolation points for all primary and secondary enchants and then the main enchants from relic,ancient and archeotech items, and then the same thing for morality items:
## Primary enchants:
```

ability_offensive_major:
  1=1,1	20=1,2	100=3,4	
  PriorityGroup=bonus_fix

ability_special_major:
  1=1,1	20=1,2	100=3,4	
  PriorityGroup=bonus_fix

ability_survival_major:
  1=1,1	20=1,2	100=3,4	
  PriorityGroup=bonus_fix

accurate_shooting_major:
  1=-1,-1	20=-1,-1	100=-1,-1	
  PriorityGroup=base_fix

all_damage_percent_major:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

All_resist_in_green:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

Allskill_cooldown_percent:
  1=-0.01,-0.02	20=-0.02,-0.04	100=-0.04,-0.08	
  PriorityGroup=bonus_multiplier

Bleed_on_physical_hit:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	
  TwoHandedDouble=1

Burn_on_heat_hit:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	
  TwoHandedDouble=1

Critical_damage_bonus:
  1=0.025,0.05	20=0.05,0.1	100=0.1,0.2	
  PriorityGroup=bonus_fix

critical_hit_chance_major:
  1=0.01,0.02	20=0.02,0.03	100=0.04,0.06	
  PriorityGroup=bonus_fix
  TwoHandedDouble=1

critical_hit_strength_major:
  1=2,3	20=4,6	100=8,12	
  PriorityGroup=bonus_fix
  TwoHandedDouble=1

Damage_alone:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	
  PriorityGroup=bonus_multiplier

Damage_in_green:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	
  PriorityGroup=bonus_multiplier

Damage_reduce_in_green:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

damage_reduce_major:
  1=1,2	20=2,4	100=4,8	
  PriorityGroup=bonus_fix

deflect_major:
  1=0.01,0.02	20=0.02,0.04	100=0.04,0.08	
  PriorityGroup=bonus_fix

dodge_against_melee_major:
  1=0.02,0.03	20=0.04,0.06	100=0.08,0.12	
  PriorityGroup=bonus_fix

dodge_against_ranged_major:
  1=0.02,0.03	20=0.04,0.06	100=0.08,0.12	
  PriorityGroup=bonus_fix

Execute_chance:
  1=1,2	20=2,3	100=4,6	
  PriorityGroup=bonus_fix

Fear_on_Crit:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	

Fear_on_Hit:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	

Heal_from_Execution:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	

Hp_fix_major:
  1=50,75	20=100,150	100=200,300	
  PriorityGroup=bonus_fix

HP_on_Crit:
  1=4,8	20=8,15	100=16,30	
  TwoHandedDouble=1

hp_per_hit_melee_major:
  1=3,5	20=6,10	100=12,20	
  PriorityGroup=bonus_fix
  TwoHandedDouble=1

hp_per_hit_ranged_and_accessory_major:
  1=2,4	20=4,8	100=8,16	
  PriorityGroup=bonus_fix
  TwoHandedDouble=1

hp_regeneration_major:
  1=3,5	20=6,10	100=12,20	
  PriorityGroup=base_fix

Increase_all_heat_damage_percent_major:
  1=0.02,0.03	20=0.04,0.06	100=0.08,0.12	
  PriorityGroup=bonus_multiplier

Increase_all_physical_damage_percent_major:
  1=0.02,0.03	20=0.04,0.06	100=0.08,0.12	
  PriorityGroup=bonus_multiplier

Increase_all_warp_damage_percent_major:
  1=0.02,0.03	20=0.04,0.06	100=0.08,0.12	
  PriorityGroup=bonus_multiplier

inoculator_capacity_major:
  1=1,1	20=2,3	100=4,6	
  PriorityGroup=base_fix

inoculator_cooldown_reduction_major:
  1=-0.05,-0.08	20=-0.1,-0.15	100=-0.2,-0.3	
  PriorityGroup=bonus_multiplier

Knockback_on_Crit:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	
  TwoHandedDouble=1

Knockback_on_Hit:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  TwoHandedDouble=1

Knockdown_on_Crit:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  TwoHandedDouble=1

melee_damage_percent_major:
  1=0.02,0.03	20=0.04,0.06	100=0.08,0.12	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

melee_damage_reduce_major:
  1=2,3	20=4,6	100=8,12	
  PriorityGroup=base_fix

Minion_Damage:
  1=0.01,0.02	20=0.02,0.04	100=0.04,0.08	
  PriorityGroup=bonus_multiplier

Minion_Damage_on_Death_Explosion_Crawler:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Minion_Damage_on_Death_Explosion_Kastelan:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Minion_Damage_reduce:
  1=1,1.5	20=2,3	100=4,6	
  PriorityGroup=bonus_fix

Minion_Heat_damage:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier

Minion_Heat_resist:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

Minion_HP:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier

Minion_HP_per_hit:
  1=3,5	20=6,10	100=12,20	
  PriorityGroup=bonus_fix

Minion_HP_per_kill:
  1=10,20	20=20,40	100=40,80	
  PriorityGroup=bonus_fix

Minion_HP_regen:
  1=1.5,2.5	20=3,5	100=6,10	
  PriorityGroup=bonus_fix

Minion_Melee_damage:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier

Minion_Physical_damage:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier

Minion_Physical_resist:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

Minion_Ranged_damage:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier

Minion_Shield:
  1=15,25	20=30,50	100=60,100	
  PriorityGroup=base_fix

Minion_Shield_regen:
  1=1.5,2.5	20=3,5	100=6,10	
  PriorityGroup=bonus_fix

Minion_Speed:
  1=0.008,0.015	20=0.015,0.03	100=0.03,0.05	
  PriorityGroup=bonus_multiplier

Minion_Suppression_damage:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier

Minion_Warp_resist:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

Movement_speed_alone:
  1=0.015,0.03	20=0.03,0.06	100=0.06,0.12	
  PriorityGroup=bonus_multiplier

Movement_speed_in_green:
  1=0.015,0.03	20=0.03,0.06	100=0.06,0.12	
  PriorityGroup=bonus_multiplier

Movement_speed_in_threat:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	
  PriorityGroup=bonus_multiplier

movement_speed_major:
  1=0.01,0.03	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=bonus_multiplier

Poison_on_physical_hit:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	
  TwoHandedDouble=1

ranged_damage_percent_major:
  1=0.02,0.03	20=0.04,0.06	100=0.08,0.12	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

ranged_damage_reduce_major:
  1=2,3	20=4,6	100=8,12	
  PriorityGroup=base_fix

resist_all_major:
  1=1,2	20=2,4	100=4,8	
  PriorityGroup=base_fix

resistance_heat_major:
  1=2,4	20=4,8	100=8,16	
  PriorityGroup=bonus_fix

resistance_physical_major:
  1=2,4	20=4,8	100=8,16	
  PriorityGroup=bonus_fix

resistance_warp_major:
  1=2,4	20=4,8	100=8,16	
  PriorityGroup=bonus_fix

Shock_on_Crit_normal:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	
  TwoHandedDouble=1

Shock_on_Hit:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  TwoHandedDouble=1

Stun_on_Crit:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  TwoHandedDouble=1

suppression_per_hit_major:
  1=5,8	20=10,16	100=20,32	
  PriorityGroup=base_fix
  TwoHandedDouble=1

suppression_regeneration_major:
  1=5,8	20=10,16	100=20,32	
  PriorityGroup=base_fix

supression_resistance_max_major:
  1=50,75	20=100,150	100=200,300	
  PriorityGroup=bonus_fix

vulnerability_duration_major:
  1=1,1	20=1,1	100=1,1	
  PriorityGroup=bonus_fix

Vulnerability_efficiency_bonust_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_fix
  TwoHandedDouble=1

Vulnerability_on_bleed:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	

Vulnerability_on_burn:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	

Vulnerability_on_hit_heat:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	

Vulnerability_on_hit_physical:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	

Vulnerability_on_hit_warp:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	

Vulnerability_on_poison:
  1=0.01,0.025	20=0.02,0.05	100=0.04,0.1	

zeal_max_major:
  1=5,8	20=10,16	100=20,32	
  PriorityGroup=bonus_fix
```
## Secondary enchants:
```

aimed_tag_skills_damage_percent_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

All_resist_alone:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

All_resist_in_Exposed:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

All_resist_in_threat:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

ammo_capacity_bonus_major:
  1=0.08,0.13	20=0.15,0.25	100=0.3,0.5	
  PriorityGroup=bonus_multiplier

area_and_large_area_tag_skills_damage_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

armour_breaking_and_armor_piercing_tag_skills_damage_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

assault_tag_skills_damage_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

Avoid_knockback_knockdown:
  1=0.08,0.13	20=0.15,0.25	100=0.3,0.5	
  PriorityGroup=base_fix

Bleed_damage:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Bleeding_suppression_bonus:
  1=0.05,0.1	20=0.1,0.2	100=0.2,0.4	
  PriorityGroup=bonus_multiplier

bonus_damage_biomancy_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

bonus_damage_pyromancy_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Burn_damage:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Burning_suppression_bonus:
  1=0.05,0.1	20=0.1,0.2	100=0.2,0.4	
  PriorityGroup=bonus_multiplier

channeled_tag_skills_damage_percent_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

combo_and_death_cult_combo_tag_skills_damage_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

Crit_chance_and_strenght_on_slow_group_major:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	

Damage_after_deflect_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  TwoHandedDouble=1

damage_bonus_in_crowd_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Damage_from_Execution:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	

Damage_in_Exposed:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

damage_percent_against_bleeding_enemies_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_fix
  TwoHandedDouble=1

damage_percent_against_chaos_cultist_major:
  1=0.04,0.06	20=0.08,0.12	100=0.16,0.24	
  PriorityGroup=bonus_fix

damage_percent_against_chaos_daemon_major:
  1=0.04,0.06	20=0.08,0.12	100=0.16,0.24	
  PriorityGroup=bonus_fix

damage_percent_against_chaos_space_marine_major:
  1=0.04,0.06	20=0.08,0.12	100=0.16,0.24	
  PriorityGroup=bonus_fix

damage_percent_against_medium_major:
  1=0.04,0.06	20=0.08,0.12	100=0.16,0.24	
  PriorityGroup=bonus_fix

damage_percent_against_normal_major:
  1=0.04,0.06	20=0.08,0.12	100=0.16,0.24	
  PriorityGroup=bonus_fix

Damage_reduce_alone:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

damage_reduce_from_salvo_channeled_major:
  1=2,3	20=4,6	100=8,12	
  PriorityGroup=bonus_fix

Damage_reduce_in_Exposed:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

Damage_reduce_in_threat:
  1=1.5,3	20=3,6	100=6,12	
  PriorityGroup=bonus_fix

dot_duration_percent_major:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

dot_tag_skills_damage_percent_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

Execution_duration:
  1=1,1	100=2,3	20=1,2	
  PriorityGroup=bonus_fix

Fear_duration:
  1=1,1	20=1,2	100=2,3	
  PriorityGroup=bonus_fix

Fear_efficiency:
  1=0.08,0.15	100=0.3,0.6	20=0.15,0.3	
  PriorityGroup=bonus_fix

fleshbane_tag_skills_damage_percent_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

free_inoculator_use_major:
  1=0.04,0.06	20=0.08,0.12	100=0.16,0.24	
  PriorityGroup=base_fix

hp_per_hit:
  1=1.5,2.5	20=3,5	100=6,10	
  PriorityGroup=bonus_fix

hp_per_kill_major:
  1=7,10	20=14,20	100=28,40	
  PriorityGroup=base_fix
  TwoHandedDouble=1

hp_regen_in_cover_major:
  1=5,8	20=10,16	100=20,32	
  PriorityGroup=base_fix

increased_damage_against_slow_group_enemies_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_fix
  TwoHandedDouble=1

inoculator_cooldown_to_zero_per_kill_major:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  PriorityGroup=base_fix

inoculator_duration_bonus_major:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

inoculator_heal_percent_major:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

inoculator_refill_bonus_major:
  1=0.1,0.15	20=0.2,0.3	100=0.4,0.6	
  PriorityGroup=bonus_multiplier

knockback_tag_skills_damage_percent_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

knockdown_tag_skills_uncontrollable_time_bonus_major:
  1=1,1	20=1,2	100=2,3	
  PriorityGroup=bonus_fix

Max_hp_from_survival:
  1=0.08,0.15	20=0.15,0.3	100=0.3,0.6	
  PriorityGroup=bonus_fix

Medium_and_elite_drops_supply_percent:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	

Movement_speed_in_Exposed:
  1=0.025,0.04	20=0.05,0.08	100=0.1,0.16	
  PriorityGroup=bonus_multiplier

overheat_reduction_major:
  1=-0.08,-0.13	20=-0.15,-0.25	100=-0.3,-0.5	
  PriorityGroup=bonus_multiplier

Poison_damage:
  1=0.05,0.08	20=0.1,0.15	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Poison_suppression_bonus:
  1=0.05,0.1	20=0.1,0.2	100=0.2,0.4	
  PriorityGroup=bonus_multiplier

resource_cost_reduction_major:
  1=-0.03,-0.05	20=-0.06,-0.1	100=-0.12,-0.2	
  PriorityGroup=bonus_multiplier

salvo_tag_skills_damage_percent_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

Shock_on_Bleeding:
  1=0.02,0.035	20=0.04,0.07	100=0.08,0.14	

Shock_on_Burn:
  1=0.02,0.035	20=0.04,0.07	100=0.08,0.14	

Shock_on_Poison:
  1=0.02,0.035	20=0.04,0.07	100=0.08,0.14	

Shock_on_vulnerability:
  1=0.02,0.04	100=0.08,0.16	20=0.04,0.08	

single_target_skills_damage_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier

skill1_cooldown_percent_major:
  1=-0.04,-0.06	20=-0.08,-0.12	100=-0.16,-0.24	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

skill1_damage_percent_major:
  1=0.05,0.08	20=0.1,0.16	100=0.2,0.32	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

skill2_cooldown_percent_major:
  1=-0.04,-0.06	20=-0.08,-0.12	100=-0.16,-0.24	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

skill2_damage_percent_major:
  1=0.05,0.08	20=0.1,0.16	100=0.2,0.32	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

skill3_cooldown_percent_major:
  1=-0.04,-0.06	20=-0.08,-0.12	100=-0.16,-0.24	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

skill3_damage_percent_major:
  1=0.05,0.08	20=0.1,0.16	100=0.2,0.32	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

skill4_cooldown_percent_major:
  1=-0.04,-0.06	20=-0.08,-0.12	100=-0.16,-0.24	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

skill4_damage_percent_major:
  1=0.05,0.08	20=0.1,0.16	100=0.2,0.32	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

slow_group_duration_percent_major:
  1=0.04,0.06	20=0.08,0.12	100=0.16,0.24	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Slow_on_Bleeding:
  1=0.02,0.035	20=0.04,0.07	100=0.08,0.14	

Slow_on_Burn:
  1=0.02,0.035	20=0.04,0.07	100=0.08,0.14	

Slow_on_Crit_normal:
  1=0.04,0.08	20=0.08,0.15	100=0.16,0.3	
  TwoHandedDouble=1

Slow_on_Hit:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  TwoHandedDouble=1

Slow_on_Poison:
  1=0.02,0.035	20=0.04,0.07	100=0.08,0.14	

Slow_on_vulnerability:
  1=0.02,0.04	100=0.08,0.16	20=0.04,0.08	

slow_shock_efficiency_major:
  1=0.03,0.05	20=0.06,0.1	100=0.12,0.2	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Stun_after_deflect_in_melee_major:
  1=0.015,0.025	20=0.03,0.05	100=0.06,0.1	
  TwoHandedDouble=1

suffered_slow_stun_duration_major:
  1=-0.07,-0.1	20=-0.14,-0.2	100=-0.28,-0.4	
  PriorityGroup=bonus_multiplier

suppression_damage_percent_major:
  1=0.025,0.05	20=0.05,0.1	100=0.1,0.2	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Suppression_from_Execution:
  1=0.02,0.035	20=0.04,0.07	100=0.08,0.14	

Suppression_per_deflect_major:
  1=0.005,0.01	20=0.005,0.01	100=0.005,0.01	

suppression_per_kill_major:
  1=10,20	20=20,40	100=40,80	
  PriorityGroup=base_fix
  TwoHandedDouble=1

Suppression_resist_from_survival:
  1=0.08,0.15	20=0.15,0.3	100=0.3,0.6	
  PriorityGroup=bonus_fix
```
## main enchants:
```

AOE_damage_bonus_to_spells:
  1=0.1,0.2	100=0.1,0.2	
  TwoHandedDouble=1

Area_damage_after_10_kills:
  1=0.5,0.5	100=0.5,0.5	
  TwoHandedDouble=1

Area_damage_when_stunned_enemy_killed:
  1=3,5	100=3,5	
  TwoHandedDouble=1

Area_large_damage_on_deadly_strike:
  1=1,1	100=1,1	

Bleed_on_Crit:
  1=1,1	100=1,1	

Bonus_crit_in_surprise:
  1=1,1	100=1,1	

Bonus_damage_after_Blocking:
  1=0.4,0.6	100=0.4,0.6	

Bonus_damage_based_on_deflect:
  1=0.01,0.01	100=0.01,0.01	

Bonus_damage_based_on_warp_heat:
  1=0.0033,0.0033	100=0.0033,0.0033	
  TwoHandedDouble=1

Bonus_damage_in_medium_range_and_damage_penalty_over_medium_range:
  1=0.2,0.3	100=0.2,0.3	
  TwoHandedDouble=1

Bonus_damage_in_surprise:
  1=0.2,0.3	100=0.2,0.3	
  TwoHandedDouble=1

Bonus_dot_damage_long_cooldown_skills:
  1=1,1	100=1,1	

Bonus_Movement_speed_based_on_suppression:
  1=1,1	100=1,1	

Cast_rosarius_force_field_when_stun_or_knockdown_suffered:
  1=1,1	100=1,1	

chance_knockback_and_slow_on_hit:
  1=0.1,0.15	100=0.1,0.15	
  TwoHandedDouble=1

Chance_to_ap_based_on_deflect:
  1=1,1	100=1,1	
  PriorityGroup=bonus_fix

Chance_to_area_damage_based_on_warp_heat:
  1=0.2,0.2	100=0.2,0.2	
  TwoHandedDouble=1

Chance_to_area_large_damage_in_force_weapon:
  1=0.1,0.2	100=0.1,0.2	
  TwoHandedDouble=1

Chance_to_avoid_enemy_attacks_and_reflect_damage:
  1=0.05,0.1	100=0.05,0.1	
  PriorityGroup=bonus_fix

chance_to_blind:
  1=0.1,0.15	100=0.1,0.15	
  TwoHandedDouble=1

Chance_to_cast_Fabricator_scatter_field_on_struck:
  1=0.03,0.05	100=0.03,0.05	

Chance_to_cast_Rosarius_force_field_on_struck:
  1=0.03,0.05	100=0.03,0.05	

Chance_to_double_damage_and_healing:
  1=0.025,0.05	100=0.025,0.05	
  TwoHandedDouble=1

chance_to_enemies_explode:
  1=0.25,0.25	100=0.25,0.25	
  TwoHandedDouble=1

Chance_to_fleshbane_based_on_deflect:
  1=1,1	100=1,1	
  PriorityGroup=bonus_fix

Chance_to_give_vulnerability_on_hit:
  1=1,1	100=1,1	

Chance_to_lightning_bolt_in_area:
  1=0.1,0.15	100=0.1,0.15	
  TwoHandedDouble=1

Chance_to_reduce_warp_heat_cost:
  1=0.05,0.08	100=0.05,0.08	

chance_to_shock_enemy_in_melee_on_struck:
  1=0.2,0.3	100=0.2,0.3	

chance_to_shock_per_hit:
  1=0.1,0.15	100=0.1,0.15	
  TwoHandedDouble=1

Chance_to_stun_after_killing:
  1=1,1	100=1,1	

Cooldown_reduction_after_teleport:
  1=1,1	100=1,1	

Damage_against_slowed_shocked_with_chance_to_stun:
  1=0.2,0.4	100=0.2,0.4	
  TwoHandedDouble=1

Damage_based_on_missing_hp:
  1=1,1	100=1,1	
  PriorityGroup=bonus_fix

Damage_bonus_based_on_debuff:
  1=0.08,0.12	100=0.08,0.12	
  TwoHandedDouble=1

Damage_buff_to_next_spell:
  1=0.1,0.2	100=0.1,0.2	

Damage_for_long_penalty_for_short_range:
  1=0.2,0.3	100=0.2,0.3	
  TwoHandedDouble=1

Damage_in_execution_bonus:
  1=0.5,0.5	100=0.5,0.5	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Damage_reduce_based_on_debuff:
  1=4,6	100=4,6	
  TwoHandedDouble=1

Damage_reduce_based_on_warp_heat:
  1=1,1	100=1,1	

Damage_reduce_in_Green_suppression:
  1=8,12	100=8,12	
  PriorityGroup=bonus_fix

Deflect_bonus_after_shield_block:
  1=0.05,0.10	100=0.05,0.10	

Double_suppression_damage_on_crit:
  1=0.5,0.5	100=0.5,0.5	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Enemy_get_Death_Mark_on_struck:
  1=1,1	100=1,1	

Enemy_get_Needler_Toxin_on_struck:
  1=1,1	100=1,1	

First_attack_bonus_in_surprise:
  1=1,2	100=1,2	
  TwoHandedDouble=1

Godlike_All_resist_in_Exposed:
  1=10,16	100=10,16	
  PriorityGroup=bonus_fix

Godlike_Assassin_dodge_cheat_in_threat:
  1=0.05,0.15	100=0.05,0.15	

Godlike_Berserk_from_large_damage:
  1=1,3	100=1,3	

Godlike_Berserk_from_Massacre:
  1=2,5	100=2,5	

Godlike_Berserk_in_Exposed:
  1=2,5	100=2,5	

Godlike_Bleed_damage:
  1=0.25,0.5	100=0.25,0.5	
  PriorityGroup=bonus_multiplier

Godlike_Bleed_damage_against_Poisoned:
  1=0.4,0.7	100=0.4,0.7	
  PriorityGroup=bonus_multiplier

Godlike_Bleed_duration_dot_long:
  1=0.1,0.3	100=0.1,0.3	
  PriorityGroup=bonus_fix

Godlike_Bleed_duration_sec:
  1=1,3	100=1,3	
  PriorityGroup=bonus_fix

Godlike_Bleed_on_Crit:
  1=0.3,0.5	100=0.3,0.5	

Godlike_Bleeding_damage_per_Physical_vulnerability:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Bleeding_on_Physical_Hit:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Bonus_Enraged_limit:
  1=2,4	100=2,4	

Godlike_Burn_damage:
  1=0.25,0.5	100=0.25,0.5	
  PriorityGroup=bonus_multiplier

Godlike_Burn_damage_per_Heat_vulnerability:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Burn_duration:
  1=1,3	100=1,3	
  PriorityGroup=bonus_fix

Godlike_Burn_on_Crit:
  1=0.3,0.5	100=0.3,0.5	

Godlike_Burn_on_Heat_Hit:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Chance_to_keep_Enraged:
  1=0.2,0.4	100=0.2,0.4	

Godlike_Cooldown_in_Berserk:
  1=-0.08,-0.15	100=-0.08,-0.15	

Godlike_Cooldown_in_threat:
  1=-0.05,-0.15	100=-0.05,-0.15	

Godlike_Crit_Chance_after_Struck:
  1=0.1,0.1	100=0.1,0.1	

Godlike_Crit_Chance_Crit_Strength_per_Berserk:
  1=2,4	100=2,4	

Godlike_Crit_Chance_from_Reserve:
  1=0.0005,0.0015	100=0.0005,0.0015	
  PriorityGroup=bonus_fix

Godlike_Crit_Chance_per_Enraged:
  1=0.02,0.04	100=0.02,0.04	
  PriorityGroup=bonus_fix

Godlike_Crit_Strength_per_Enraged:
  1=2,4	100=2,4	
  PriorityGroup=bonus_fix

Godlike_Critical_damage_bonus:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_fix

Godlike_Damage_after_Struck:
  1=0.15,0.25	100=0.15,0.25	

Godlike_Damage_after_summon:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Damage_against_Afraid:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_fix

Godlike_Damage_against_Bleeding:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_fix

Godlike_Damage_against_Blinded:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_fix

Godlike_Damage_against_Burning:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_fix

Godlike_Damage_against_per_Vulnerability:
  1=0.03,0.05	100=0.03,0.05	

Godlike_Damage_against_Poisoned:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_fix

Godlike_Damage_against_Shocked_Slowed:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_fix

Godlike_Damage_against_Stunned:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_fix

Godlike_Damage_for_Afraid:
  1=-0.1,-0.2	100=-0.1,-0.2	

Godlike_Damage_for_aimed_in_Focused:
  1=0.4,0.6	100=0.4,0.6	
  PriorityGroup=bonus_multiplier

Godlike_Damage_for_summoned:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Damage_in_Enraged:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Godlike_Damage_in_Exposed:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Godlike_Damage_in_Focused:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_multiplier

Godlike_Damage_in_green:
  1=0.15,0.25	100=0.15,0.25	
  PriorityGroup=bonus_multiplier

Godlike_Damage_in_threat:
  1=0.15,0.25	100=0.15,0.25	
  PriorityGroup=bonus_multiplier

Godlike_Damage_on_Shield_Lost:
  1=0.3,0.6	100=0.3,0.6	

Godlike_Damage_per_Berserk:
  1=0.04,0.06	100=0.04,0.06	
  PriorityGroup=bonus_multiplier

Godlike_Damage_per_Enraged:
  1=0.04,0.06	100=0.04,0.06	
  PriorityGroup=bonus_multiplier

Godlike_Damage_per_Enraged_special:
  1=0.06,0.1	100=0.06,0.1	

Godlike_Damage_per_Minion_in_Big_Aura:
  1=0.03,0.05	100=0.03,0.05	
  PriorityGroup=bonus_multiplier

Godlike_Damage_reduce_in_Berserk:
  1=8,12	100=8,12	
  PriorityGroup=bonus_fix

Godlike_Damage_reduce_in_Exposed:
  1=2,4	100=2,4	
  PriorityGroup=bonus_fix

Godlike_Damage_reduce_in_threat:
  1=8,12	100=8,12	
  PriorityGroup=bonus_fix

Godlike_Damage_reduce_on_Big_Struck:
  1=10,20	100=10,20	

Godlike_Damage_reduce_per_Kastellan_robot:
  1=3,5	100=3,5	
  PriorityGroup=bonus_fix

Godlike_Damage_reduce_per_Minion:
  1=0.5,1	100=0.5,1	
  PriorityGroup=bonus_fix

Godlike_Damage_reflect_on_Shield_Struck:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Datapool_per_kill:
  1=1,2	100=1,2	
  PriorityGroup=bonus_fix

Godlike_Datapool_per_kill_on_High_Reserve:
  1=1,3	100=1,3	

Godlike_Debuff_duration_in_Exposed:
  1=-0.3,-0.6	100=-0.3,-0.6	

Godlike_Debuff_duration_in_Focused:
  1=-0.3,-0.6	100=-0.3,-0.6	

Godlike_Dodge_in_red:
  1=0.08,0.12	100=0.08,0.12	
  PriorityGroup=bonus_fix

Godlike_Dot_Bleed_in_Berserk_special:
  1=0.4,0.6	100=0.4,0.6	

Godlike_Enraged_on_Crit:
  1=1,1	100=1,1	

Godlike_Enraged_on_kill:
  1=0.5,1	100=0.5,1	

Godlike_Enraged_on_struck:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Execution_buff_in_Focused:
  1=40,60	100=40,60	

Godlike_Exposed_bonus:
  1=0.1,0.1	100=0.1,0.1	
  PriorityGroup=bonus_fix

Godlike_Fear_Aura_in_Enraged:
  1=1,1	100=1,1	

Godlike_Fear_duration:
  1=1,3	100=1,3	
  PriorityGroup=bonus_fix

Godlike_Fear_on_Hit_in_Focused:
  1=0.2,0.4	100=0.2,0.4	

Godlike_Fear_on_Kill_in_Berserk:
  1=0.2,0.4	100=0.2,0.4	

Godlike_Focused_in_green:
  1=1,1	100=1,1	

Godlike_Focused_in_High_HP:
  1=80,90	100=80,90	

Godlike_Focused_on_Crit_Kill:
  1=3,5	100=3,5	

Godlike_Focused_while_channeling:
  1=1,1	100=1,1	

Godlike_Heal_for_everyone_on_Crit:
  1=0.003,0.006	100=0.003,0.006	

Godlike_Heal_on_Crit:
  1=30,60	100=30,60	

Godlike_Heal_on_Minion_death:
  1=3,5	100=3,5	

Godlike_Heal_on_Shield_Struck:
  1=0.3,0.6	100=0.3,0.6	

Godlike_Heat_Vulnerability_on_Burn:
  1=1,1	100=1,1	

Godlike_HP_on_minion_kill:
  1=100,150	100=100,150	

Godlike_HP_per_hit_for_everyone:
  1=20,30	100=20,30	

Godlike_HP_per_hit_in_Exposed:
  1=20,30	100=20,30	
  PriorityGroup=bonus_fix

Godlike_HP_per_hit_per_Berserk:
  1=6,12	100=6,12	
  PriorityGroup=bonus_fix

Godlike_HP_per_hit_per_Enraged:
  1=4,8	100=4,8	
  PriorityGroup=bonus_fix

Godlike_HP_regen_per_Active_vulnerability:
  1=3,5	100=3,5	

Godlike_HP_regen_per_Berserk:
  1=6,12	100=6,12	
  PriorityGroup=bonus_fix

Godlike_HP_regen_percent_special:
  1=0.02,0.04	100=0.02,0.04	
  PriorityGroup=bonus_fix

Godlike_HP_Suppression_on_Kill_in_Berserk:
  1=40,80	100=40,80	

Godlike_Inoculator_duration_while_Shielded:
  1=0.15,0.3	100=0.15,0.3	

Godlike_Invulnerability_on_Big_Struck:
  1=30,20	100=30,20	

Godlike_Invulnerability_on_kill_in_Exposed:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Knockback_on_hit_against_Afraid:
  1=0.4,0.6	100=0.4,0.6	

Godlike_Lower_suppression_damage_on_only_Shield_Struck:
  1=20,30	100=20,30	
  PriorityGroup=bonus_fix

Godlike_Minion_Damage_on_kill:
  1=0.03,0.05	100=0.03,0.05	

Godlike_Miss_chance_for_Afraid:
  1=0.05,0.1	100=0.05,0.1	

Godlike_Miss_Chance_for_Shock:
  1=0.05,0.1	100=0.05,0.1	

Godlike_Movement_HP_regen_buff_on_Big_Struck:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Movement_speed_in_Berserk:
  1=0.1,0.2	100=0.1,0.2	
  PriorityGroup=bonus_multiplier

Godlike_Movement_speed_in_Focused:
  1=0.08,0.16	100=0.08,0.16	
  PriorityGroup=bonus_multiplier

Godlike_Movement_speed_in_green:
  1=0.08,0.16	100=0.08,0.16	
  PriorityGroup=bonus_multiplier

Godlike_Movement_speed_per_Active_vulnerability:
  1=-0.05,-0.1	100=-0.05,-0.1	

Godlike_Movement_speed_while_Shielded:
  1=0.08,0.16	100=0.08,0.16	
  PriorityGroup=bonus_multiplier

Godlike_Physical_resist_in_Exposed:
  1=4,6	100=4,6	
  PriorityGroup=bonus_fix

Godlike_Poidon_damage:
  1=0.25,0.5	100=0.25,0.5	
  PriorityGroup=bonus_multiplier

Godlike_Poison_damage_against_Bleeding:
  1=0.4,0.7	100=0.4,0.7	
  PriorityGroup=bonus_multiplier

Godlike_Poison_damage_per_Physical_vulnerability:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Poison_duration_dot_long:
  1=0.1,0.3	100=0.1,0.3	
  PriorityGroup=bonus_fix

Godlike_Poison_on_Crit:
  1=0.3,0.5	100=0.3,0.5	

Godlike_Poison_on_Physical_Hit:
  1=0.1,0.2	100=0.1,0.2	

Godlike_Ranged_damage_per_Turret:
  1=0.1,0.15	100=0.1,0.15	
  PriorityGroup=bonus_multiplier

Godlike_Reserve:
  1=-0.1,-0.15	100=-0.1,-0.15	
  PriorityGroup=bonus_fix

Godlike_Resist_equalizer_in_Berserk:
  1=1,1	100=1,1	

Godlike_Resource_cost_in_Focused:
  1=-0.1,-0.3	100=-0.1,-0.3	
  PriorityGroup=bonus_multiplier

Godlike_Shield_HP_max:
  1=0.15,0.3	100=0.15,0.3	
  PriorityGroup=bonus_multiplier

Godlike_Shield_HP_per_kill:
  1=50,100	100=50,100	
  PriorityGroup=bonus_fix

Godlike_Shield_HP_per_resource:
  1=20,30	100=20,30	
  PriorityGroup=bonus_fix

Godlike_Shock_Aura_in_Enraged:
  1=1,1	100=1,1	

Godlike_Shock_on_Bleeding:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Shock_on_Burn:
  1=0.3,0.3	100=0.3,0.3	

Godlike_Shock_on_Crit:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Shock_on_Hit:
  1=0.08,0.16	100=0.08,0.16	

Godlike_Shock_on_hit_against_Vulnerable:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Shock_on_Hit_in_Enraged:
  1=0.3,0.6	100=0.3,0.6	

Godlike_Shock_on_Poison:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Shock_on_Stun:
  1=0.3,0.5	100=0.3,0.5	

Godlike_Slow_on_Bleeding:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Slow_on_Blind:
  1=0.3,0.5	100=0.3,0.5	

Godlike_Slow_on_Burn:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Slow_on_Hit:
  1=0.08,0.16	100=0.08,0.16	

Godlike_Slow_on_Hit_in_Enraged:
  1=0.3,0.6	100=0.3,0.6	

Godlike_Slow_on_Poison:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Slow_Shock_duration:
  1=1,3	100=1,3	
  PriorityGroup=bonus_fix

Godlike_Summon_cost_on_kill:
  1=-0.3,-0.5	100=-0.3,-0.5	

Godlike_Suppression_damage_against_Afraid:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_fix

Godlike_Suppression_damage_against_Bleeding:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_fix

Godlike_Suppression_damage_against_Blinded:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_fix

Godlike_Suppression_damage_against_Burning:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_fix

Godlike_Suppression_damage_against_Poisoned:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_fix

Godlike_Suppression_damage_against_Slow_Shock:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_fix

Godlike_Suppression_damage_in_Enraged:
  1=0.2,0.4	100=0.2,0.4	
  PriorityGroup=bonus_multiplier

Godlike_Suppression_damage_per_Berserk:
  1=0.04,0.06	100=0.04,0.06	
  PriorityGroup=bonus_multiplier

Godlike_Suppression_Heal_on_Crit:
  1=40,60	100=40,60	

Godlike_Suppression_Heal_on_Shield_Struck:
  1=0.25,0.5	100=0.25,0.5	

Godlike_Suppression_per_hit_in_red:
  1=40,60	100=40,60	
  PriorityGroup=bonus_fix

Godlike_Suppression_per_kill:
  1=80,120	100=80,120	
  PriorityGroup=base_fix

Godlike_Suppression_per_kill_in_yellow:
  1=100,200	100=100,200	
  PriorityGroup=bonus_fix

Godlike_Suppression_regen_in_cover:
  1=0.5,1	100=0.5,1	
  PriorityGroup=bonus_multiplier

Godlike_Suppression_regen_in_Exposed:
  1=1,2	100=1,2	
  PriorityGroup=bonus_multiplier

Godlike_Suppression_regen_in_yellow:
  1=0.3,0.5	100=0.3,0.5	
  PriorityGroup=bonus_multiplier

Godlike_Vulnerability_duration:
  1=1,2	100=1,2	
  PriorityGroup=bonus_fix

Godlike_Vulnerability_on_Crit:
  1=1,1	100=1,1	

Godlike_Vulnerability_on_debuff:
  1=0.2,0.4	100=0.2,0.4	

Godlike_Vulnerability_on_hit:
  1=0.2,0.3	100=0.2,0.3	

Godlike_Warp_Heat_reduction_in_threat:
  1=1,2	100=1,2	

Heal_on_Crit:
  1=0.04,0.08	100=0.04,0.08	
  TwoHandedDouble=1

Heal_on_deadly_strikes:
  1=0.5,0.5	100=0.5,0.5	
  TwoHandedDouble=1

Heal_on_kill_daemon:
  1=0.05,0.08	100=0.05,0.08	
  TwoHandedDouble=1

Hp_and_suppress_gain_per_zeal_spent:
  1=0.02,0.02	100=0.02,0.02	

Hp_regen_based_on_adrenalin:
  1=0.33,0.33	100=0.33,0.33	

Hp_regen_from_missing_hp:
  1=1,1	100=1,1	
  PriorityGroup=bonus_fix

HP_regen_in_execution_bonus:
  1=150,250	100=150,250	
  PriorityGroup=bonus_fix

MinionGodlike_Damage:
  1=0.1,0.15	100=0.1,0.15	
  PriorityGroup=bonus_multiplier

MinionGodlike_Damage_on_Low_HP:
  1=0.2,0.5	100=0.2,0.5	
  PriorityGroup=bonus_multiplier

MinionGodlike_Heat_resist:
  1=20,50	100=20,50	
  PriorityGroup=bonus_fix

MinionGodlike_Physical_resist:
  1=20,50	100=20,50	
  PriorityGroup=bonus_fix

More_rockets_demolition_armor:
  1=1,1	100=1,1	

More_warp_damage_on_low_life:
  1=0.2,0.3	100=0.2,0.3	
  PriorityGroup=bonus_multiplier
  TwoHandedDouble=1

Movement_bonus_if_no_damage_received:
  1=0.1,0.15	100=0.1,0.15	
  PriorityGroup=bonus_multiplier

Movement_speed_after_spell_cast:
  1=0.15,0.25	100=0.15,0.25	

Nova_after_deflect:
  1=0.08,0.12	100=0.08,0.12	

Reflect_damage_based_on_missing_hp:
  1=0.4,0.6	100=0.4,0.6	

Reflect_damage_based_on_warp_heat:
  1=0.33,0.33	100=0.33,0.33	
  PriorityGroup=bonus_fix

Reflect_deflected_damage:
  1=0.15,0.25	100=0.15,0.25	

Reverse_damage_based_on_warp_heat:
  1=0.1,0.1	100=0.1,0.1	
  PriorityGroup=bonus_fix

Rosarius_force_field_on_Crit:
  1=0.02,0.03	100=0.02,0.03	
  TwoHandedDouble=1

Shock_enemies_on_struck:
  1=1,1	100=1,1	

Shock_on_Crit:
  1=1,1	100=1,1	

Shock_small_aura_on_kill:
  1=1,1	100=1,1	

Skill1_cost_reduction:
  1=-0.4,-0.6	100=-0.4,-0.6	
  PriorityGroup=bonus_multiplier

Slow_on_Crit:
  1=1,1	100=1,1	

Sniper_shot_gain_dot_poison:
  1=1,1	100=1,1	

Special_hp_and_suppression_regen:
  1=120,180	100=120,180	

Suppression_gain_and_pain_per_deflect:
  1=100,100	100=100,100	

Surprise_duration_bonus_after_stealth:
  1=1,1	100=1,1	

toxin_token_on_hit:
  1=-0.03,-0.05	100=-0.03,-0.05	

Warp_heat_per_sec:
  1=-2,-2	100=-2,-2	
  PriorityGroup=bonus_fix

Warp_heat_reduction_bonus:
  1=-2,-2	100=-2,-2	
  TwoHandedDouble=1

Zeal_on_Crit:
  1=1,1	100=1,1	

Zeal_per_kill:
  1=1,1	100=1,1	
```
## morality main enchants:
```

Blessed_Armour_Blind_Plus_Dodge_on_Struck:
  1=1,1	100=1,1	

Blessed_Armour_Damage_per_Enemy:
  1=1,2	100=1,2	

Blessed_Armour_DoT_immunity:
  1=0.05,0.1	100=0.05,0.1	

Blessed_Armour_DR_nocap:
  1=5,5	100=5,5	
  PriorityGroup=bonus_fix

Blessed_Armour_HP_on_Kill_specific:
  1=100,100	100=100,100	

Blessed_Armour_HP_regen_Cheat:
  1=1,1	100=1,1	

Blessed_Armour_Invulnerability_on_Kill:
  1=1,1	100=1,1	

Blessed_Armour_Low_Warp_Damage:
  1=0.5,0.5	100=0.5,0.5	
  PriorityGroup=bonus_multiplier

Blessed_Armour_Shock_on_Struck:
  1=1,1	100=1,1	

Blessed_Armour_Warp_tenth:
  1=0.1,0.1	100=0.1,0.1	
  PriorityGroup=bonus_fix

Blessed_Weapon_Blind_on_Kill:
  1=1,1	100=1,1	

Blessed_Weapon_Crit_Chance_nocap:
  1=1,1	100=1,1	

Blessed_Weapon_Damage_Against_Crowd:
  1=1,1	100=1,1	

Blessed_Weapon_Damage_Against_Demons:
  1=0.4,0.8	100=0.4,0.8	

Blessed_Weapon_Damage_Against_Types:
  1=1,1	100=1,1	

Blessed_Weapon_Heat_and_Burn:
  1=1,1	100=1,1	

Blessed_Weapon_Instagib:
  1=1,1	100=1,1	

Blessed_Weapon_Low_HP_Buff:
  1=1,1	100=1,1	

Blessed_Weapon_Shock_on_Kill:
  1=0.5,0.5	100=0.5,0.5	

Blessed_Weapon_Surprise_Buff:
  1=1,1	100=1,1	

Demonic_Armour_Buff_from_Warp:
  1=1,1	100=1,1	

Demonic_Armour_Damage_after_stuck:
  1=1,1	100=1,1	

Demonic_Armour_Damage_from_Bleed_DoT:
  1=1,1	100=1,1	

Demonic_Armour_Dodge_on_Dodge:
  1=1,1	100=1,1	

Demonic_Armour_Flee_on_Death:
  1=1,1	100=1,1	

Demonic_Armour_Heal_from_Poison_DoT:
  1=1,1	100=1,1	

Demonic_Armour_HP_Regen:
  1=1,1	100=1,1	
  PriorityGroup=bonus_fix

Demonic_Armour_Low_HP_DR:
  1=1,1	100=1,1	
  PriorityGroup=bonus_fix

Demonic_Armour_Stealth_cheat:
  1=1,1	100=1,1	

Demonic_Weapon_Bleed_DoT_On_Hit:
  1=0.2,0.5	100=0.2,0.5	

Demonic_Weapon_Buff_on_Multikill:
  1=1,1	100=1,1	

Demonic_Weapon_Damage_on_Kill:
  1=1,1	100=1,1	

Demonic_Weapon_Halucination_On_Hit:
  1=0.1,0.3	100=0.1,0.3	

Demonic_Weapon_Poison_DoT_On_Hit:
  1=0.1,0.3	100=0.1,0.3	

Demonic_Weapon_Slow_on_Kill:
  1=1,1	100=1,1	

Demonic_Weapon_Spawn_Nurgling_On_Kill:
  1=0.1,0.3	100=0.1,0.3	

Demonic_Weapon_Temporary_Cellrot_On_Hit:
  1=1,1	100=1,1	

Demonic_Weapon_Warp_damage:
  1=1,1	100=1,1	

Demonic_Weapon_Warpheat_level_damage:
  1=1,1	100=1,1	
