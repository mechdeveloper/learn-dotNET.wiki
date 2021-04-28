# ASP.NET Core Web API 101



On Windows 10 machine 

- Install mongodb community 
  <https://www.mongodb.com/try/download/community?tck=docs_server>
- Install mongodb compass
  <https://www.mongodb.com/try/download/compass>
- MongoDB is installed at `C:\Program Files\MongoDB` by default. 
  - Add `C:\Program Files\MongoDB\Server\<version_number>\bin` to the Path environment variable.
  - For my case I have added following to the path environment variable
    `C:\Program Files\MongoDB\Server\4.4\bin`
- Now you can use mongo shell via Windows Terminal or Powershell
- Create Database and Insert data using mongo shell or GUI MongoDB Compass

```
mongo

use cookbook

db.createCollection('recipes')

db.recipes.insertMany([{'created':'2021-01-15','description':'Carribbean Rum Punch is great dish','directions':[], 'ingredients':[],'recipe_id':'0CO35W05', 'tags':[],'title':'Caribbean Rum Punch','updated':'2021-01-15'}, {'created':'2021-01-15','description':'Trinidad Pelau is delicious','directions':[], 'ingredients':[],'recipe_id':'JHTVK4QQ', 'tags':[],'title':'Trinidad Pelau','updated':'2021-01-15'}])

db.recipes.find({}).pretty()
```