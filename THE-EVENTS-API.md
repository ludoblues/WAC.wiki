# The Events API

The event API use webSockets.

> The User have to be logged in throught the [REST API's route authentication](https://github.com/ludoblues/WAC/wiki/THE-REST-API#connectfacebook_idtoken) in order to connect the webSocket Server.
Every anonymous hand checking will be rejected for security reasons. 

## The "Event JSON" Model
This is the sufficient datas to draw the whole table and to animate the happening action.  
It is send at every events to ensure a perfect synchronisation.  
Up to you to pick some parts of it, or draw the whole scene at every events.  

```` js
{
  "action": {
    "author": 0,
    "name": "bet",
    "value": 100
  },
  "table": {
    "cards": [
      { "force": 5, "color": 0 },
      { "force": 6, "color": 0 },
      { "force": 12, "color": 2 }
    ],
    "players": [
      { 
        "pseudo": "John Doe",
        "avatar": "/img/avatars/john.jpeg",
        "state": "Bet 100",
        "chips": {
          "inPocket": 800,
          "onTable": 100,
          "inGame": 100
        }
      }
    ],
    "actor": 3, // refers to table.players[3]
    "dealer": 2 // refers to table.players[2]
  }
}
````

## The Table's Events
###deal (server -> client)
* event slug: ``deal``
* description: This event action's value is composed by an array representing the players to serve in the restricted order. 
* action's value model: 
```` js
[
  { "owner": 0 }, // Serve player 0 left card
  { "owner": 1 }, // Then player 1 left card
  { "owner": 0 }, // Then player 0 right card
  { "owner": 1 }  // Then player 1 right card
]
````

###give-cards (server -> client)
* event slug: ``give-cards``
* description: This event is fired just after [the deal action](https://github.com/ludoblues/WAC/wiki/THE-EVENTS-API#deal-server---client), in order to provide each players their real hand independently (for security reasons). 
* action's value model: 
```` json
[
  { "force": 14, "color": 0 }, // Here is your left card
  { "force": 14, "color": 1 }  // And your right one
]
````

###burn (server -> client)
* event slug: ``burn``
* action's value model: 
```` json
[
  { "force": 14, "color": 2 }, 
  { "force": 14, "color": 3 },
  { "force": 2, "color": 0 }
]
````

###resolve (server -> client)
* event slug: ``resolve``
* description: This event is fired when the hand is done, it's time to elect the winner and to restitute the chips. The JSON will include every players that win and loose chips.
* action's value model: 
```` json
[
  { "owner": 0, "caption": "Four of a Kind of AS", "gain": 3000 }, 
  { "owner": 1, "caption": "Pair of King, Kicker 3", "gain": -1000 },
  { "owner": 2, "caption": "High King", "gain": -1000 }
]
````

## The Players's Events
###awake (server -> client)
* event slug: ``awake``
* description: Event that tells that the specified player starts to think which action to play (see [the actions duration](https://github.com/ludoblues/WAC/wiki/Actions-Durations))
* action's value model: 0 //The player's array index

###speak (server <-> client)
* event slug: ``speak``
* action's value model: 'Hi everyone !'

###sitout (server <-> client)
* event slug: ``sitout``
* action's value model: 1 (player)

###sitin (server <-> client)
* event slug: ``sitin``
* action's value model: 1 (player)

###money (server <- client)
* event slug: ``money``
* description: The server can't trust money actions so it will be automatically determined from the amount sent.
* action's value model: <0 (fold) || 0 (check) || >0 (bet/raise/all-in)

###fold (server <-> client)
* event slug: ``fold``

###check (server -> client)
* event slug: ``check``

###bet (server -> client)
* event slug: ``bet``
* action's value model: 100

###raise (server -> client)
* event slug: ``raise``
* action's value model: 100

###all-in (server -> client)
* event slug: ``all-in``
* action's value model: 100