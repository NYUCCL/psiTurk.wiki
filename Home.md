Welcome to the psiTurk wiki! We hope to put some helpful documentation here in the future, but we haven't even finalized the API yet!  In the meantime, [here](http://gureckislab.org/cogsci_workshop/) is a link to some slides we presented at CogSci2013 in Berlin.  Use arrow keys to navigate.

User's Guide
============

0. [[Forward]] (Anna)
1. [[Installation]] (Todd)
  * Mac
    - [[Macintosh Configuration]]
    - XCode
    - (Enthought Canopy?)
    - git
    - pip
  * Linux
    - git
    - pip
  * Windows
    - Ut oh...
  * Cloud-based
    - TBA

2. [[Quickstart]]
  - Sign up for AWS account.
  - Sign up for MTurk requester account.
  - Launch dashboard.
  - Launch experiment.

3. [[Step-by-step tutorials]]
  * Up and running with the Stroop task. (Todd)
    - Load demo code
    - Launch dashboard
    - Setup
      - Set URL, title, duration, ect.
    - Launch in sandbox (for debugging)
    - Check HIT at workersandbox.mturk.com
    - Run self in experiment
    - Export data in dashboard
    - Show how to pay self
    - Finally, show how to run live on AMT

4. [[Anatomy of a project]]
  - Present file structure and where to find things
  - Describe the role and relationship of each key file

5. [[Configuring psiTurk]] (Jay)
  * Database
    - SQLite
    - MySQL/PostgreSQL
  * Dashboard
    - Entering AMS credentials
    - Configuring server
    - Configuring database
    - etc.
  * Config.txt
    - Parallel dashboard where applicable

6. [[Recording and saving data]] (Doug)
  Using the Stroop task, cover using
  - psiturk.recordTrialData
  - psiturk.recordUnstructuredData
  - psiturk.saveData

7. [[Crediting participants]]
  - Dashboard
  - Directly on AMT site

8. [[Basics and/or references on external libraries]]
  - Jquery
  - Backbone
  - Underscore

9. [[FAQ]]

API Reference (Doug)
====================

* [[psiturk.taskdata]]
  - .get()
* [[psiturk.recordTrialData]]
* [[psiturk.recordUnstructuredData]]
* [[psiturk.saveData]]
* [[psiturk.finishInstructions]]
* [[psiturk.teardown]]
* Others?
- Crediting participants
- Basics usage of external libraries
- FAQs

API Reference
=============
- [[Example experiments]]

