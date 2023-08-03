# **CUSTOM RESPONSE SETUP**
First up info on the custom response feature:
<br>  The Custom Response Feature was added to VA's BOT on 3/8/2023 in update V6.1

<br><br>**How to setup**:
<br>Json format for it is like this:-
<br>{
<br>"":{
<br>   "keywords":[
<br>   ""
<br>    ],
<br>    "type":"",
<br>    "caps":,
<br>    "response":""
<br>  }
<br>}

<br><br>In the "type" the values could be "any" or "all", If the value is set to "any" the if any of the words provided in keywords are found in the message it will trigger the response.
If the value is set to "all" only if all the words provided in the keywords list are present in the message the response will be triggered.

<br><br>In the "caps" the values could be "true" or "false". if the value is set to true it will be case-sensitive and if set to false it will be incase-sensitive.

<br><br>**Examples:-**

<br><br>Greeting response:

<br>{
<br>"greetings":{
<br>    "keywords":[
<br>      "hello",
<br>      "hi"
<br>    ],
<br>    "type":"any",
<br>    "caps":false,
<br>    "response":"Hello how are you, have a nice day!"
<br>  }
<br>}

<br>Lore response:
<br>{
<br>"LORE":{
<br>    "keywords":[
<br>      "AOIWUHcAIs87SADB&As7eg",
<br>      "wa8shdwawdbnAAWNIDGHWudhnawH"
<br>    ],
<br>    "type":"all",
<br>    "caps"true:,
<br>    "response":"U are looking great!"
<br>  }
<br>}
<br>Combined
<br>{
<br>"greetings":{
<br>    "keywords":[
<br>      "hello",
<br>      "hi"
<br>   ],
<br>    "type":"any",
<br>    "caps":false,
<br>    "response":"Hello how are you, have a nice day!"
<br>  },
<br>"LORE":{
<br>    "keywords":[
<br>      "AOIWUHcAIs87SADB&As7eg",
<br>      "wa8shdwawdbnAAWNIDGHWudhnawH"
<br>    ],
<br>    "type":"all",
<br>    "caps"true:,
<br>    "response":"U are looking great!"
<br>  }
<br>}
<br><br>You can also write it in one line like this: {"greetings":{"keywords":["hello", "hi"],"type":"any","caps":false,"response":"Hello how are you, have a nice day!"}}