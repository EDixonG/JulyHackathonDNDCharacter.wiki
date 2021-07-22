Welcome to the JulyHackathonDNDCharacter wiki!
Contact Record Type
Custom Fields:
Race - Multipicklist
AARAKOCRA
DRAGONBORN
DWARF
ELF
GENASI
GNOME
GOLIATH
HALF-ELF
HALF-ORC
HALFLING
HUMAN
TIEFLING
AASIMAR

Class - Multipicklist
ARTIFICER
BARBARIAN
BARD
CLERIC
DRUID
FIGHTER
MONK
PALADIN
RANGER
ROGUE
SORCERER
WARLOCK
WIZARD

Hair Color - Text
Eye Color - Text
Age - Number

Gender - Picklist
Male
Female 
Other

Strength - Number
Dexterity - Number
Constitution - Number
Intelligience - Number
Wisdom - Number
Charisma - Number
Ability total - calculation field / Validation rule sum of all stats cant exceed 27

Character Description - lookup relationship w/ Background Pool Object

Background Pool
Description - Text Area 
Background Pool Custom Object
Description - Text Area 

backgroundGenerator(String characterName, String characterBackground, String characterClass) returns a semi-randomly generated background story as a single string