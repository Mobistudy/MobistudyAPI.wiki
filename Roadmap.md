Mobistudy roadmap
=================

Roadmap for the whole project, including API, Web and App.

## Version 0.1.x (MVC)

- [X] create study
- [X] informed consent
- [X] forms, data query
- [X] create and manage users, teams, participants
- [X] security and access control

## Version 0.2.x (ALPHA)

- [X] Docker image for the server
- [X] migrate to quasar 1.x
- [X] internationalisation
- [X] introduce automated tests
- [X] if no pincode is set on phone, refuse to start the app
- [X] invite-only studies
- [X] use encrypted db on the app
- [X] 6MWT task
- [X] Queen's college step test
- [X] data collection from a wearable device 
- [X] step test task
- [X] data from wearable(s) task
- [ ] peak flow meter task

## Version 0.3.x (BETA)

- [ ] long data should be stored on files
- [ ] migrate from moment to [Luxon](https://github.com/moment/luxon) or even [nothing](https://github.com/LyteFM/You-Dont-Need-Momentjs)
- [ ] adopt [simple JSON notation](https://github.com/mpnally/Terrifically-Simple-JSON), get rid of `_key`
- [ ] participants' access to the website
- [ ] forms can be drafted and be made public
- [ ] external integrations through a well-defined API (?)
- [ ] test studies
- [ ] audit log should not store results from tasks, just a link to where the data is
- [ ] add pictures and markdown text in questions and some fields
- [ ] educational content, with markdown, pictures and links
- [ ] new activities like snap a picture, propose educational content
- [ ] patient's timeline on app (can use the audit log ?)
- [ ] export data in CSV for researchers

## Version 1.0.x (LAUNCH)

- [ ] independent security audit
- [ ] have data collected in separate DB for each study, each study DB can be remote
- [ ] generalised scoring for forms/questionnaires (a function that generates an array of scores + their names)
- [ ] deepilnk for invitation study

## Version 1.1.x (SPAGHETTI)

- [ ] marketplace where to sell/buy extra components
- [ ] booking of appointments like with [GPs](https://developer.nhs.uk/gp-connect-specification-versions/) or with [commercial software](https://www.scheduleonce.com/integrations)
- [ ] anonymised export of data
