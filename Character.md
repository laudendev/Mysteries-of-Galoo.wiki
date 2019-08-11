These are all the functions included in the character class


-**equip**(game_item, position) arguments are a dictionary and int respectively
                                                  equips armor weapon or amulet to equipment

-**remove_item**(game_item, position) arguments are a dictionary (equipment item) and a int respectively
                                  removes equipment item from equipment

-**remove_inventory_item**(item, quantity) arguments are a dictionary (inventory item) and a int respectively
                                  removes item with quantity of 
                                  how many from inventory

-**attack**(target) argument is a another character object returns how much damage the attacker did

-**defend**() no arguments increases health attribute by defense attribute

-**update_experience_to_go**() displays the experience needed to level up

-**increase_experience_ceiling**() increases the amount of experience needed to level up for next level

-**check_level**() checks if the character object has earned enough experience points to level up

-**add_experience_points**() adds experience points to the character object

-**level_up**() adds one level to character object

-**playerinfo**() displays character object information
           
-**display_equipment**() displays character object equipment

-**display_inventory**() displays character object inventory
 
-**add_to_inventory**(item) argument is a dictionary adds item to inventory