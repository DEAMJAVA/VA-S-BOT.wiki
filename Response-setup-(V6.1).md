**# CUSTOM RESPONSE SETUP**
First up info on the custom response feature:
  The Custom Response Feature was added to VA's BOT on 3/8/2023 in update V6.1

How to setup:
Json format for it is like this:-
{
"":{
    "keywords":[
      ""
    ],
    "type":"",
    "caps":,
    "response":""
  }
}

In the "type" the values could be "any" or "all", If the value is set to "any" the if any of the words provided in keywords are found in the message it will trigger the response.
If the value is set to "all" only if all the words provided in the keywords list are present in the message the response will be triggered.

In the "caps" the values could be "true" or "false". if the value is set to true it will be case-sensitive and if set to false it will be incase-sensitive.

Examples:-

Greeting response:

{
"greetings":{
    "keywords":[
      "hello",
      "hi"
    ],
    "type":"any",
    "caps":false,
    "response":"Hello how are you, have a nice day!"
  }
}

Lore response:
{
"LORE":{
    "keywords":[
      "AOIWUHcAIs87SADB&As7eg",
      "wa8shdwawdbnAAWNIDGHWudhnawH"
    ],
    "type":"all",
    "caps"true:,
    "response":"U are looking great!"
  }
}
Combined
{
"greetings":{
    "keywords":[
      "hello",
      "hi"
    ],
    "type":"any",
    "caps":false,
    "response":"Hello how are you, have a nice day!"
  },
"LORE":{
    "keywords":[
      "AOIWUHcAIs87SADB&As7eg",
      "wa8shdwawdbnAAWNIDGHWudhnawH"
    ],
    "type":"all",
    "caps"true:,
    "response":"U are looking great!"
  }
}