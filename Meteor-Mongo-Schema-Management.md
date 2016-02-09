### Background: SandForms
For the "Required Responses" story, we needed to change the structure of the Prompt object type - adding a boolean attribute "required."  This was a perfect opportunity to develop a strategy for managing changes to the object and object-document specification (what used to be called "schema").

### Background: Meteor and MongoDB
Meteor is fairly tightly coupled to MongoDB - that's the persistence layer that developers are expected to use, and so it's the choice that leads to the smallest amount of fighting the framework.

#### Schemalessness
NoSQL databases like Mongo take pride in being "schemaless;" in other words, unlike an SQL database, a NoSQL database will typically accept a document of any structure into any collection.  This approach has advantages for flexibility, especially early in development of a feature, but there's no free lunch here:  If you don't control the structure of documents placed into the database, then your application must accept and deal with any kind of document coming back out - no less work than imposing schema on insert, and far more difficult to test/maintain.

So we are left with two problems:  First, we must ensure that all inserts to a collection conform to the expected document structure.  And second, we must ensure that when the expected document structure changes, existing documents are modified to conform to that structure.

#### Imposing Schema on Insert/Update
For the first problem, the solution is fairly simple:  The Mongo Collection object has an insert() method which accepts any document structure.  The easiest fix is to add a create() method which receives either an object or a set of parameters, and creates a properly-formed document for insertion:  
```javascript
  Meteor.methods({  
    'Prompts.create': function(promptText, promptRequired) {  
      if (typeof promptRequired === 'undefined') {  // default value for promptRequired
        promptRequired = false;
      }

      check(promptText, String);  // Test for proper data type
      check(promptRequired, Boolean);
      var order = incrementCounter(Counters, "promptOrder");
      if(promptText != "") {
          return Prompts.insert({text: promptText, 
            required: promptRequired,
            order: order});
      }
    }
  }); 
```   
A similar approach can be even more helpful for updates, as a malformed "update" request can easily corrupt the structure of the updated document.

#### Maintaining Schema on Existing Documents
For the second problem, we need a way to modify existing documents to conform to an expected newer specification.  In other words, we need migrations.

### The Current Solution: Meteor-Migrations
After a brief search we selected the [percolatestudio:meteor-migrations](https://github.com/percolatestudio/meteor-migrations) package, as it provides lightweight document-structure migrations, and not a lot more; if necessary it can be replaced later with ease.

Meteor-migrations takes a high-level approach very similar to most popular relational migration packages (e.g. dbdeploy, EF Code-First, etc):
* Each change or collection of simultaneous changes to schema (e.g. document structure specification) is a migration, and is placed in a JS file with sequential numbering and a descriptive filename, e.g. "001_Prompts_Add_Required.js"
* Each migration contains an "up" method (which applies the changes contained in the migration) and a "down" method (which removes the changes if the migration needs to be reverted).
* The history of which migrations have been applied to a particular instance is stored in a collection within the Mongo database called "migrations."
* In order to update a database, the application must explicitly request migration like this:  
`        Migrations.migrateTo('latest');`  
It's logical to place the migrateTo call within a Meteor.startup() call, so that migrations are always run at application startup.

#### Sample Migration
Here's the migration which adds the boolean "required" property to all "prompts" documents.  It can be found in `sandforms/server/migrations/001_add_required_prompt.js`:
```javascript
Migrations.add({
  version: 1,
  up: function() {
    Prompts.update(
      {required: {$exists: false}},
      {$set: {required: true}},
      {multi: true}
      );
  },
  down: function() {
    Prompts.update(
      {required: {$exists: true}},
      {$unset: {required: ""}},
      {multi: true}
      );
  }
});
```

#### Locked Migrations
If a migration throws an exception, then Meteor-Migrations places a lock on the migrations, to prevent further migration attempts.  The idea is, if an exception is thrown, then the schema may have been left in some intermediate or corrupted state, and manual inspection/repair may be necessary.  SandForms contains a rudimentary lock test which does not presently interrupt application startup:
```javascript
  if (Migrations.areLocked()) {
    console.log('Migrations locked!  Application should terminate')
  } else {
    console.log('Migrations are not locked - proceeding');
  }
```

If you encounter a locked migration (hopefully in a test!), the sequence to unlock is as follows:  

0. Fix your migration so it won't throw again ;)
1. Launch meteor
2. In a separate login session, access Mongo via `meteor mongo`
3. If the lock is in the application database, `use mongo`.  Otherwise, `show databases` and select the database corresponding to the test instance that is locked.
4. Unlock as follows: `db.migrations.update({}, {$set: {locked: false}})`
5. Close the Mongo console with `exit`.
6. Relaunch meteor.

#### Testing
We created Jasmine server-integration tests for the first migration, and I feel this pattern should serve well for future migration testing.  It's probably simpler to show the code than to explain in text how it works:
```javascript
describe("migrations", function() {
  it("should start up with v1 schema", function() {
    Prompts.remove({});

    Prompts.create("Hello");

    var searchResults = Prompts.find({required: {$exists: true}}).fetch();

    expect(searchResults.length).toEqual(1);
  });

  it("should migrate down from v1 properly", function() {
    Prompts.remove({});

    Prompts.create("Hello again");

    Migrations.migrateTo(1);
    Migrations.migrateTo(0);

    var searchResults = Prompts.find({required: {$exists: true}}).fetch();

    expect(searchResults.length).toEqual(0);
  });
});
```

-- Berke & Michael