
Our initial work on the "Required Form Fields" story [[(here)|Implementing Required form fields in Meteor]] included an attempt to add server-side validation for answers to required questions.  On the first try, we got stuck because we could not get meaningful behavior out of our tests for the validation operation.

After some more trial and error, we have a solution: Server-side data validation is working, and so are its tests.  Here are our latest findings:

### Meteor's Mongo collection read/update/delete methods are always asynchronous on the client.
Reference here: <http://docs.meteor.com/#/full/insert>

Our unexpected behavior was due to test code proceeding before delete/insert/update operations were complete.  Fortunately, the collection objects support callbacks upon operation completion, and the Jasmine test methods provide an optional manual-completion operation which can be placed at the end of a callback and thus delay test execution until asynchronous methods have completed.
Reference here: <http://jasmine.github.io/2.4/introduction.html#section-Asynchronous_Support>

Here's an example test from SandForms, with significant lines noted in comments:   

```javascript
  it("should accept submissions with required fields populated", 
          function(done) {  // note the optional "done" parameter
    var submission = {
      responses: [
      { promptId: 'id-1', text: '' }
      { promptId: 'id-2', text: 'things' }
      { promptId: 'id-3', text: 'stuff' }
      ]
    };

    Submissions.insert(submission, function(error, result) {
      expect(error).toBeUndefined();
      expect(result).not.toBe(false);
      var insertedSubmission = Submissions.find({  // Calling find within the callback from insert
        _id: result
      }).fetch();

      expect(insertedSubmission.length).toEqual(1);
      done();  // Calling done() at the end of the innermost callback
    });
  });
```

### It's possible to add a static delay for async operations with no callback.
There is also the case, for instance when dealing with UI tests that address DOM objects, that an asynchronous method may not offer a callback.  In those cases, it's possible to impose a static delay time using `setTimeout` along with `done` in order to let async operations with no callback complete before proceeding.  Here's an example from a toy experimental project:   

```javascript
  it("should store data submitted via the form and be able to retrieve it", function(done) {

    var firstValue = "first test";
    var secondValue = "second test";
    var thirdValue = "third test";
    $("#first-input").val(firstValue);
    $("#second-input").val(secondValue);
    $("#third-input").val(thirdValue);
    $("#submit-form").click();
    console.log("first things first");
    setTimeout(function() {  // setTimeout will pause for the specified time, then run the callback.
      // Here we are waiting for the call to server from #submit-form.click() to complete before inspecting the data.
      console.log("Pausing 2 seconds...");
      var items = Items.find({}).fetch();

      console.log("retrieved items:");
      console.log(items);
      firstOut = items[0];
      expect(firstOut.first).toEqual(firstValue);
      expect(firstOut.second).toEqual(secondValue);
      expect(firstOut.third).toEqual(thirdValue);
      done();
    }, 2000);  // delay time in milliseconds
  });
```