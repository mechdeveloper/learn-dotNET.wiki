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

### Add connection details of MongoDatabase to `appsettings.json`

```json
"MongoDatabase": {
  "ConnectionString": "mongodb://localhost:27017",
  "DatabseName": "cookbook",
  "RecipesCollectionname":  "recipes"
},
```

### Add Nuget package `MongoDB.Driver`
- This is the official MongoDB package



***

## Validating request payloads [12 of 18] | Beginner's Series to: Web APIs

### Validation Attributes 

Builtin validation attributes in .NET

- Required
- MaxLength
- MinLength
- Phone
- Email
- CreditCard
- Range
- Compare

We can also create our own custom validation attribute if we want to.

After Validation we need to report back those errors to the client - There's a spec for that

### Problem Details for HTTP APIs
- RFC 7807
- common uniformed way to report errors back to the calling client 
- it's already built-in and implemented inside asp.net core 

To access built-in validation attributes we have to add using statement

```C#
using System.ComponentModel.DataAnnotations;
```

Now we can imply these validation attributes to the properties of our recipes record.


## Updating data with JsonPatch [13 of 18] | Beginner's Series to: Web APIs

- PUT / PATCH to update resources 
- With PUT updates are issued by replacing entire resources
- With PATCH we can update individual properties inside of a given resource
- We can implement incremental updates using JSON Patch

### JSON Patch 
- RFC 6902
- JSON Patch is a spec that defines how we can issue updates to resources inside of our web APIs
- Supported Operations
  - add, remove, replace, move, copy and test

- Libraries for various programming languages 
  - C#, Go, Scala, Python, etc..

- Support for JSON patch is not enabled by default in ASP.NET Core 
  - Install nuget packages 
  - Microsoft.AspNetCore.JsonPatch
  - Microsoft.AspNetCore.Mvc.NewtonsoftJson
  - Swashbuckle.AspNetCore.Newtonsoft

- Enable these features on `Startup.cs` file
  - `ConfigureServices` add `services.AddControllers().AddNewtonsoftJson();`
  - Also add Newtonsoft support for swagger UI (.AddSwaggerGenNewtonsoftSupport();)
- Update controller


## Handling Errors [14 of 18] | Beginner's Series to: Web APIs

## Documenting APIs with OpenAPI/Swagger [15 of 18] | Beginner's Series to: Web APIs

##  