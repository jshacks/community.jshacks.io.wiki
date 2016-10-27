# Here's are some general pointers for making community.jshacks.io:

**Tagline**: Where the community starts hacking

**Objective**: Make the efforts & achievements of members visible and encourage & streamline the process of contributing for new members

**Mission**: Jump-start the open source movement in Romania

## Technology Considerations:
(please take this part as open to debate)

The architecture is rather straightforward:
-- a job system that aggregates information from Github and stores it in a structured way
-- a client that provides visualization of that data without complex user interaction

In this scenario an end to end framework will make the two systems coupled which will increase development cycles, decrease contributors potential and have a tool on a more fragile infrastructure to maintain.

To overcome this, we can opt for a real time database that acts as glue between the job system and the visualization part (e.g. Firebase or similar)

```
Job --> |~~~~~~~~~~~~~~|
Job --> | Real Time DB | --> Client
Job --> |~~~~~~~~~~~~~~|
Job System
```

Jobs are single files that use the octonode module to connect to github, fetch data and push data to the RealTime DB.

This decreases our costs for a DO instance - it will only run jobs at a certain interval (not necessary in parallel). As a V2 we could migrate these Jobs in a lambda system and have a scheduling & cost per processing out of the box.

## Client system
Firebase has CDN delivery so the Client code can be hosted there without the need for a server to deliver the client assets, app.js and index.html files.

When the client instantiates it creates a link to the Firebase instance and will be updated on every change.

We can use any Front End system (React/Angular/etc) but the lighter the better - I'm proposing RiotJS as it has a very small learning curve. You can check out and example here (a simple TodoMVC):
https://github.com/riot/examples/blob/gh-pages/todo-app/todo.tag

Developing these systems can be done in parallel by different teams without one knowing what the other is doing.

The only thing that matters is that the data structure is consistent in the Real Time DB.

## General Structure:

* community.jshacks.io/projects/PROJECT-NAME
** Name, Description
** Authors (personal links, pics, etc)
** PowerPoint / Video Presentation
** Technologies (logos + lines of code)
** Stats (lines of code, commits, stars, watchers, forks, etc)
** Link to "View Online"

- community.jshacks.io/members/MEMBER-NAME
-- Name, Description
-- Personal Links (linkedin, blog, etc)
-- Stats (lines of code, commits, followers, following, etc)
-- Contributor on Projects
-- Activity/History

* community.jshacks.io/communities/COMMUNITY-NAME
** Name, Description
** Past and Current Events (integrate with Meetup / Facebook)
** Members List (correlated with github users)
** Saved presentations from Speakers

- community.jshacks.io
-- Organization Graphic (commits over time/contributions over time)
-- Stats (locs, star, no.members, etc)
-- Events (with stats)
-- Communities (with stats)

of course add to these the connection pages with the lists of members, communities, projects, etc