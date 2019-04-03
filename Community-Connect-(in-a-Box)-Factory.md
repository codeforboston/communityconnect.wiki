## Overall Goal
Make it easy for small clinics with lists of (health) resources to get their own lists into a digital resource mapping solution (in this case, a deployed CC site) 


## Current State of things
Right now a technical person could easily* make this happen using the CC code with the following steps:
1. Create & publish a spreadsheet with their data
2. Fork the codebase
3. Update the spreadsheet id in the codebase to be theirs
4. Deploy (netlify, heroku, GitHub pages, etc) 


*for some definition of easy


## Objectives
* We want to make this as easy as possible for a non-techincal person.
* We don't want any control of their spreadsheet. They are the subject matter experts on the best resources for their clients.
* Keep it sustainable- make it as easy as possible for these sites to exist with minimal effort from the Community Connect team.
* Eventual objective: allow discovery & sharing of data between clinics

## Early design considerations
* What will the URLs for these community sites look like?
* How will we push updates to the community sites?
* Who is responsible for hosting the site? (CC or Community Site)
* How should we 'version' the format of the xls?

## and now for some fabulous ascii art tech diagrams
```
     / \            / \            / \
   /     \        /     \        /     \     
 /         \    /         \    /         \   
+—---------—+  +—---------—+  +—---------—+  
|  Revere   |  |  Everett  |  |  Timtown  |  
|  Clinic   |  |  Clinic   |  |  Clinic   |  
+-----------+  +-----------+  +-----------+  
               
[ a CC Site ]  [ a CC Site ]  [ a CC Site ]  
      |       .       |              |        
      |      .        |              |        
      V    |_         V              V        
 +--------+     +---------+     +---------+    
 | Revere |     | Everett |     | Timtown |    
 |  xls   |     |   xls   |     |   xls   |    
 +--------+     +---------+     +---------+    
```

Note: The example of allowing Everett to use Revere's data is out of scope right now