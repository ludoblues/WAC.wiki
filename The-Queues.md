##update-contest

###Routing Keys: 
  - player.points.update
  - contest.over

### Shape:
````
----
{ 'player', contestId: '', player: { _id: '', points: '' } }
----
{ contestId: '', player: { _id: '', points: '' } }
----
{ contestId: '' } 
````

### Description
This queue is in charge of transfering the information that a player's points incrementation should be done.

It has been merged with the ``contest.over`` publications, since the end's contest procedure cannot be dired wince we are not sure that every players points has been updated first (it could corrupted the rank order).  

The comsummer's bahavior is defined from the routing key, itself extracted from the message.

The scenario case: A table that started sunday night end up monday morning.
The contest will be "done" (jackpot ready to split), at the same time that the last players will earn their points. These events has to be synchronized thought this queue.

##