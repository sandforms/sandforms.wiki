
We encountered an interesting bug today...  Commit [99e660](https://github.com/sandforms/sandforms/commit/99e660ca8f0a22cbf3149023466a2e18ae2ade6d) broke insert of submission documents, but not in the meteor dev environment - only in a vagrant-spk session (and possibly in "real" SandStorm).

It turned out that the problem was with the following line:  
```javascript
var requiredPrompts = Prompts.find({$and: [{required: true}, {deleted: {$not: {$eq: true}}}]}).fetch();
```  
The `$eq` operator was introduced in MongoDB 3.0, but the `$ne` operator is much older.  We were thus able to fix the bug quite simply.  The new line is:  
```javascript
var requiredPrompts = Prompts.find({$and: [{required: true}, {deleted: {$ne: true}}]}).fetch();
```  
After quite a bit of time digging, we were unable to find a method of inspecting the Mongo version within the vagrant-spk session; but the nature of the problem and solution would suggest that the VM run in a vagrant-spk session is likely running an older version of MongoDB.  After downloading the newest version of vagrant-spk and using the newest base machine, the problem persisted.  

We're eager to test the Mongo behavior in a "live" Sandstorm instance and see what happens (and maybe even inspect the Mongo version!); our hope is that this problem is simply with the configuration of the vagrant package or some peculiarity of vagrant-spk.

But for the time being, please be aware:  
1. MongoDB may work differently within a vagrant-spk session from how it works in a simple meteor dev session - test carefully.
2. In particular, newer operators such as `$eq` may create problems.

