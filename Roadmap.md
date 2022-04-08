Mobistudy roadmap
=================

Roadmap for the whole project, including API, Web and App.

## Version 0.1.x

- [X] create study
- [X] informed consent
- [X] forms, data query
- [X] create and manage users, teams, participants
- [X] security and access control

## Version 0.2.x

- [X] Docker image for the server
- [X] migrate to quasar 1.x
- [X] internationalisation
- [X] introduce automated tests
- [X] if no pincode is set on phone, refuse to start the app
- [X] invite-only studies
- [X] use encrypted db on the app
- [X] position + environment task
- [X] scheduling at given times
- [X] long task data should be stored on files
- [X] tasks:
  - [X] 6MWT task
  - [X] Queen's college step test
  - [X] data collection from a wearable device 
  - [X] step test task
  - [X] data from wearable(s) task
  - [X] peak flow meter task
  - [X] pulseoximeter task

## Version 0.3.x

- [ ] all data should be stored on file
- [ ] common, simplified structure for tasks results
- [ ] forms can be drafted and belong to teams
- [X] tasks:
  - [X] finger tapping task
  - [X] timed up and go test
  - [X] drawing test
  - [X] vocalization test
- [ ] audit log should not store results from tasks, just a link to where the data is
  
## Version 0.4.x

- [ ] adopt [simple JSON notation](https://github.com/mpnally/Terrifically-Simple-JSON), get rid of `_key`
- [ ] test studies
- [ ] patient's timeline on app (can use the audit log ?)
- [ ] migrate from moment to [Luxon](https://github.com/moment/luxon) or even [nothing](https://github.com/LyteFM/You-Dont-Need-Momentjs)

## Version 0.5.x

- [ ] participants' access to the website
- [ ] external integrations through a well-defined API (?)
- [ ] add pictures and markdown text in questions and some fields
- [ ] educational content, with markdown, pictures and links

## Version 1.0.x (LAUNCH)

- [ ] independent security audit
- [ ] have data collected in separate DB for each study, each study DB can be remote
- [ ] generalised scoring for forms/questionnaires (a function that generates an array of scores + their names)
- [ ] deepilnk for invitation study

## Version 1.1.x (SPAGHETTI)

- [ ] marketplace where to sell/buy extra components
- [ ] booking of appointments like with [GPs](https://developer.nhs.uk/gp-connect-specification-versions/) or with [commercial software](https://www.scheduleonce.com/integrations)
- [ ] anonymised export of data
