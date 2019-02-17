# Database schema

Mad Liberation's database is one DynamoDB table, called seders.

## Primary key
The primary key is room_code|lib_id.

room_code is the partition key, lib_id is the sort key.

room_code is six capital letters.

lib_id is the type of item, which can be seder, participant, script, or lib, optionally followed by # (hash) and then a number giving the script number, participant number, or lib number. These numbers are required for scripts, participants, and libs.

## Global secondary index

There is a global secondary index script_index, a number, that:
1. Identifies the record as being a script, and
1. Gives the order in which the scripts should be listed on the Pick Your Script page.

## Implementation status

Storage of scripts and libs in the table, and the GSI, are not implemented yet.