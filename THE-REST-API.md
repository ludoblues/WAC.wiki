##The REST API

### POST /connect/\<FACEBOOK_ID\>/\<TOKEN\>

>This route aims to connect user (register or login).
* params:
 * ``FACEBOOK_ID``: \<STRING\>
 * ``TOKEN``: \<STRING\>
* response:
```` json
{
  "_id": "1g2h3r321fr5fr5f6er4fre3",
  "name": "John Doe",
  "email": "john.doe@wac.com",
  "avatar": "./img/avatars/john.jpeg",
  "credits": {
    "available": 2,
    "max": 3
  },
  "points": {
    "current": 90,
    "lim": 100
  },
  "money": {
    "total": 3000,
    "available": 1000,
    "requested": 1000,
    "given": 1000
  },
  "consecutiveVictories": 2
}
````

### POST /logout

>The user has obviously to be logged in.
* params:
 * ``FACEBOOK_ID``: \<STRING\>
 * ``TOKEN``: \<STRING\>
* response:
 * ``{}``

### GET /rank/contest/\<FROM\>/\<TO\>
>Return a slice of the current championship ranking.
* params:
 * ``FROM``: \<INT\>
 * ``TO``: \<TO\>
* response:
```` json
[
  {
    "pseudo": "John Doe",
    "points": 1000
  },
  {
    "pseudo": "Max LaMenace",
    "points": 900
  }
]
````

### GET /rank/money/\<FROM\>/\<TO\>
>Return a slice of money winners.
* params:
 * ``FROM``: \<INT\>
 * ``TO``: \<TO\>
* response:
```` json
[
  {
    "pseudo": "John Doe",
    "money": 1000
  },
  {
    "pseudo": "Max LaMenace",
    "money": 900
  }
]
````