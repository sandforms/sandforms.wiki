# Jan 14

## Super-speedy-retro

Chandni: OurWalmart could use a safe way for employees to submit feedback.

We can tack as UX.. or maybe separately as "outreach". I think the latter

Pam: the CSS refactor was accidentally pushed to master and resulted in crazy history and merge headaches

We could change process slightly to always use pull requests, even if we are working as a pair and merge the pull request immediately. Maybe we can block commits to master other than github PRs?

Action items:
Jack: track OurWalmart as an org to reach out to
Jack: see if we can prevent commits straight to master

## Showcases

### Pam: CSS Refactor

* had to upgrade to Meteor 1.2 to use the materialize package
* lots of css classes for positioning is a code smell, templates are much cleaner now
* materialize is still used for style, but not for the layout
* flexbox!
* still needs to be merged and is blocking other development, Meteor 1.2 upgrade broke tests

### Valarie (channeled through Jack): SimplySecure

* [SimplySecure](https://simplysecure.org/) is an organization that helps free software security projects with usability
* We submitted a request to them but haven't heard back yet
* Their site is currently not loading CSS, oops (working again now!)

### Tom+James (channeled though Jack): Prevent empty submit

* Problem: we were getting empty submits
* Solution: require at least one question to be answered when submitting a form
* Yerusha: could we make it an "are you sure prompt?" Jack: we discussed it and decided to keep it simple, would be open to an "are you sure?" if there is any use-case for an empty prompt. This is a good user research question!
* Good screenshot here: https://github.com/sandforms/sandforms/pull/38
* Still needs a review and merge. Merge is blocked on CSS Refactor but review can happen. **Who can review this PR?**

## What's next?

The big feature: Second question type (text area). Mockups and write-up here: https://trello.com/c/73OUqg6o/117-add-text-area-question-type

Also:

* Some bug fixes from the last release (?)
* Usability research (Valarie)
* SandForms Tutorial (Yerusha, Monica, Kylie)

## When can we release next?

* Chandni: Let's shoot for the fourth friday at the end of Feb, that way we can show the office what progress we've made
* Jack: Ah we also have a HOD coming up at the end of March. I think we can do this by the end of Feb though
* End of Feb it is! Jack will create calendar event

## 

# December 9
### What went well
- Release
  - We did our first release! yay!
  - Working product
  - We have a positive review on the app store!
- Onboarding
  - Trello board seemed to be a good point of entry for context
  - awesome README to help people join and contribute
  - easy to get SandStorm account
- Practices and patterns
  - Commit norms
  - meeting regularly
- Contributing
  - Being encouraged to contribute has been great
  - Great committment of Sandformers
  - Continue to have lots of participants
- Meteor is getting less painful

### What needs improvement
- Product Vision
  - I never have a cohesive vision for how my card fits with other work being done
  - What are our priority cards?
    - "getting it out there"
    - making SandForms more usable
    - security features
  - More up front design involvement and focus on usability
  - Ways to make our value proposition clear
    - some impromptu brainstorming:
      - "protecting individual"
      - "empowering people"
      - "control/own your own data"
      - "share/voice your opinion without fear"
      - "helping under-served people use alternative means to communicate that are accessible"
      - "truly user-oriented project"
- Path to get the word out about SandForms
- CSS/Materialize
  - how do we refactor CSS?
- Knowledge Sharing
  - people solo-ing on unknown tasks
  - Jack has been soloing too much
  - low comms activity
  - putting people on cards without telling them
- Documentation
  - Dev docs for contributing are sparse. got better idea of how to work by pairing
  - cards feel vague
- Better attendance at Hack Nights
- CI Pipeline

### Open Questions
- Are we considering anonymous polling?
- Forks or direct commit access?
- Do we have competition?
- Do you feel confident committing code?
- What's our testing strategy / current situation?
- Does our organization of Trello need some grooming? Why are there so many Trello columns?
- What is the definition of success for 1st release and future releases?
- How often are the releases? Who says what goes into a release?
  - desire for shorter sprints with a clearer direction

### Action Items
- Someone to become a SME in Meteor and Sandstorm besides Jack
- Jack will find a pair every time he wants to code :)
- Nathan will clean up Trello
- Regular check-ins every month:
  - Showcase of what people are currently working on (doesn't matter if done or in progress)
  - Retro
- Getting forms into hands of users for testing (Valerie owns this)
  - user testing
  - user research
  - deciding on problems we want to solve for our users and balancing this with the need/desire to be "feature complete"


# July 20 (or 21?)

- [ ] Sand Up! Check in on in-progress cards, anything to share? any blockers?
* Tony/Rosalie/Tamara: Worked on User Journey over lunch solidifying our assumptions about the way the user wants to interact with Sandforms. Wireframes were put on hold to be worked on as a group
* Chadni/Jack: Researched who has access to Sandforms and what systems it can be run on (Mac, Windows, Linux = a-okay!) Did research about user login/session handling by Sandstorm
* Jack: Addressed pull request rituals. Contemplated testing frameworks (Mochajs or Jasmine. Let it be known if you have a preference)
* Yakira/Nathan: Poked into Meteor/Polymer integration and found it may not be sustainable. (Polymer is still very new, plus it's by google). Looked into other options for web components, as doing all the UI sounds exhausting
* Max: Needs to be added to github to finish setting up pipeline. Getting his id to Jack soon.
- [ ] Check in on Github and Trello access
- [ ] Other Discussion
* We interviewed Alison! Fuze recordings to be available soon
* To use or not use MongoDB? Nothing conclusive here
* Which UX library/framework should we use, if not Polymer?
* How does the session information and user data get to our apps through Sandstorm? Magic! Just kidding. Technically it's through Cap'n Proto, but the easiest answer is it's safely managed for us. 

- [ ] Hacking gathering Thursday night!

# July 13, Hopes and Fears, Early Tech Discussion, Early Design Thinking

Hopes / Fears

Invite everyone to github org

Share findings on Sandstorm

Share findings on Meteor

- Meteor/Polymer
  - does not work out of the box
  - https://github.com/ecwyne/meteor-polymer
  - there is a branch for Polymer 1.0
  - may have to be an either or
  - pros/cons
    - meteor
      - don’t have to tackle sandstorm-files during build
      - collaborative editing could be almost free
    - polymer
      - style is good out of the box
      - would make client validation easy

License Discussion
MIT License, simple and open
Public domain?

Product with Tony

![Hopes](https://cloud.githubusercontent.com/assets/1058938/8681777/4e82d1b0-2a1e-11e5-8cb9-4e0afb7e7475.JPG)
![Fears](https://cloud.githubusercontent.com/assets/1058938/8682021/94ed2370-2a1f-11e5-8959-7e4f65d78fc4.JPG)

# July 8, First Meeting

Objective: to contribute to a “forms” component of Sandstorm that could serve as an alternative to Google forms 

Estimated amount of work: seems just about right for 3 ish months!

Leadership team: In addition to Jack and Rosalie, ideally includes an XD and a product person

Users: Rae as a persona, along with others in the office (to make it as universally user-friendly as possible)

Goals for tomorrow: 
-Identify meeting days and times (hack nights)
- set up groups to take on a few tasks 
-Start thinking about how best to use Thursday June 30 night (in the new office!)

- Intro to Sandstorm
  - Involvement so far
  - Hacker slides
  - Hack nights
  - Library freedom project
- App to build: Forms (unless anyone strongly objects)
- Will Rae be our customer?
- Roadmap
  - Project management system (Trello?)
  - Next steps
- Schedule next meeting
- Questions

NOTES

intros and why am I here

Nathan
- interest in security
- interested in finding out what Sandstorm is
Yakira
- like self hosting but don’t want to spend time configuring
- make it more secure than google!
Ashley
- into p3
Max
- into p3
Tony
- use web development to amplify efforts of people doing social justice work
Rosalie
- cool to be around people who are activated by privacy and security
Chandni
- we all sign our lives away to third parties without reading TOS
