**UPDATE**: there is a follow up to this story [here](Testing-Asynchronous-Methods-with-Jasmine)  
 
We recently implemented a feature which allows you (as an [Owner](Lexicon of Terminology)) to specify if you want to make your [Prompts](Lexicon of Terminology) required for the [Responder](Lexicon of Terminology) to fill in before the submission.

There are essentially two activities related to enable a "required prompt" feature implementation. 

One is from the [Owner](Lexicon of Terminology) perspective to define which [Prompts](Lexicon of Terminology) will be required for [Responder](Lexicon of Terminology) to fill. The other activity is in the [Responder](Lexicon of Terminology)'s side and about validating if the prompts are filled correctly.

First part is easy to implement and test, just add a checkbox to the UI called "required" and save the value to Prompts collection in Mongo (using Meteor API). Second part is a little bit more involved than the first part.

You need to list some prompts in the submission UI as required and then validate them and give error messages accordingly in the UI. 

### Client side validation
For the client side forms validation we wanted use a framework instead of reinventing another validation framework for the [2,000,001](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=form+validation+library)st time. What we expected from such a framework was:
* Understand interact with HTML form elements by itself, so we wouldn't use jQuery or similar tools to reach to HTML elements and read their values to create an object model and validate that object model against the rules we again created 
 to automatically understand display of the messages 
* Manage the UI interaction. Which means we won't be coding triggering the validation according to input element key presses or showing the validation error notifications or making them disappear when everything is in order. 
* No need to support shared validation definitions between client and server side, as we have learned, in Meteor server side validation works differently and not necessarily usable out of the box with an object validation model approach. To go into details, most of the object validation frameworks offer validation within the object not supporting rule definitions crossing object boundaries, which was what we were trying to do (validate submission.response by looking at prompts.required).    

We evaluated many validation frameworks for this purpose starting obvious choice [JQuery Validation Meteor package](https://atmospherejs.com/themeteorchef/jquery-validation). 

Although, JQuery Validation almost all satisfied our conditions, the Meteor distribution was glitchy and do not effectively worked out for us. One of the notable problems was the case error message not triggering validation rules for the rest of the form if first input's required condition met. When we debug we saw jquery validation's internal model was set correctly as to which elements valid which are not, but UI notification was not showing up or it didn't prevent form submit. We spent most of our time trying to make jquery validation work with our simple form, but at the end gave up and looked for alternatives.

One of the interesting frameworks worth looking - as it is listed higher on the google search and seems to have the features we needed - was [Parsley](http://parsleyjs.org/). 

![screenshot](http://s27.postimg.org/gsnzpmmtf/Screen_Shot_2016_02_04_at_3_02_47_PM.png)

But we were quickly disillusioned when we saw the [simplest demo](http://parsleyjs.org/doc/examples/simple.html) in their official examples page was not working properly (just enter email and nothing else, and it says the form is valid, click validate again and this time it says invalid form, if you enter name but leave all other empty this time it complains about required fields, tested with Chrome v47 on OSX Yosemite).

At the end we found [verify.js](http://verifyjs.com/) out to be feasible for validation, and [notify.js](https://notifyjs.com/) under the hood for the visual message. verify.js is fairly easy to use and does not need you to implement much code on the JavaScript side. You can get away with just decorating your input elements with verify.js attributes and validation will work at the time of submit. Then the only thing we need to do is make sure verify() method is called when page rendered by Meteor (normally, w/o Meteor, this is not needed):

    Template.submit.onRendered(function() {
       ...
       $('#submit-form').verify(); // Bind verify.js to the form
    }); 

We also wanted to customize the visual design of the validation notification box a little bit, we fell back to notify.js API and declared very lightweight and temporary default styles for our notification box and where it should appear relative to input message boxes. In the future we probably be changing these notification visual design with a more thematically compliant one.

### Server side validation
Second part of the submission validation was in the server-side. You should recognize that things becomes tricky when we talk about "server-side" in a Meteor application where you don't necessarily have visible boundaries between client and server. That means we need to identify first, where we need to put the validation logic in JavaScript code, as we intended verify.js becomes useless in a non-HTML non-form context. The default way to make this happen in Meteor is using 'allow' or 'deny' functions of your Mongo collection object:

    Submissions = new Mongo.Collection("submissions");

    Submissions.allow({
      insert: function() {
        // implement validation and return boolean, below line accepts everything
        return true;
      }
    });

So what we did inside the allow was getting all prompts collection from Mongo (remember each SandStorm document is a contained application with its own database, so no worries about getting all prompts as what we were getting is just one sandstorm form's prompts) and then check for its required-ness and check if submission.responses collection have a corresponding response (with prompt id relation) and if it is populated. Easier to implement than describe. 

As we are following the TDD approach, we wrote our Jasmine spec first with a failing test then implement the functionality in the allow block... but things didn't go as we expected. 

We started to write an integration test on the server side (writing unit tests in the server side are not currently supported by Meteor and Velocity), but after spending some time to diagnose the execution problems we had and because essentially our integration test was to hit all layers of the application anyway, we decided to carry the integration test to the client side for better debugging capabilities without any reasonable change: 

    // tests/jasmine/client/integration/SubmissionsSpec.js
    describe("Client integration tests for Submissions", function() {

    it("should reject submissions with empty string in required fields", function() {
        withOwner(function() {
            var oldPrompts = Prompts.find({}).fetch();
            for (var i = 0; i < oldPrompts.length; i++) {
                Prompts.remove({
                    _id: oldPrompts[i]._id
                });
            }

            var prompts = [{
                _id: 'id-1',
                text: 'name',
                required: false
            }, {
                _id: 'id-2',
                text: 'fav_food',
                required: true
            }, {
                _id: 'id-3',
                text: 'activity',
                required: true
            }];

            for (var i = 0; i < prompts.length; i++) {
                Prompts.insert(prompts[i]);
            }

            var oldSubs = Submissions.find({});
            for (var i = 0; i < oldSubs.length; i++) {
                Submissions.remove({
                    _id: oldSubs[i]._id
                });
            }
        });

        var submission = {
            sumissionId: "23423rg45g",
            responses: [{
                promptId: 'id-14534',
                text: 'stuffs'
            }, {
                promptId: 'id-342342',
                text: ''
            }, {
                promptId: 'id-3',
                text: 'here'
            }]
        };

        Submissions.insert(submission, function(error, result) {
            console.log("result: " + result);
            console.log("error: " + error);
        });

        var subs = Submissions.find({}).fetch();
        var insertedSubmission = Submissions.find({
            sumissionId: "23423rg45g"
        }).fetch();

        expect(insertedSubmission.length).toEqual(0);
    })

    });
 
and we had the red. Following the TDD methodology, we proceeded to implement the passing code:

    // collections/submission.js
    Submissions.allow({
      insert: function(userId, submission) {

        var requiredPrompts = Prompts.find({$and: [{required: true}, {deleted: {$not: {$eq: true}}}]}).fetch();

        var areAnyRequiredPromptsNotRespondedTo = requiredPrompts.some(function(prompt) {
          return !submission.responses.some(function(response) {
            return ((response.promptId === prompt._id) && (response.text !== ''));
          }) 
        });

        return !areAnyRequiredPromptsNotRespondedTo;
      }
    });

The problem with the whole setting was although everything looks dandy, test never became green. When we manually tested, we saw that it was preventing empty fields from posting (we disabled client side validation before) but the test never became green. This is a hard to debug situation as I stated before, with Meteor server and client boundaries are hard to perceive and when you are testing with Velocity mirror instances comes into play.

After spending a lot of time trying to solve the puzzle, we decided client side validation would be enough and there is no need to implement a server side required field validation at this time. We may need to address server side business and validation enforcement problem in the future for more crucial features that we are yet to tackle. 

When that time comes, we will post another article about how we have solved that problem. 

Michael & Berke pairing.

**We posted a [follow up](Testing-Asynchronous-Methods-with-Jasmine) on how to resolve testing issue about this story.**