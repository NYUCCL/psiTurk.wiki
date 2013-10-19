Welcome to psiTurk's documentation. To start, you'll first need to install **psiTurk**. Instructions can be found on the [[Getting psiTurk installed on your computer]] page. Afterwards, head over to [[Quickstart]], or for a more detailed tutorial demonstrating how to setup a simple experiment with **psiTurk**, visit [[Getting up and running with the basic Stroop task]]. 

User's Guide
============

- [[Foreword]]
  - [The psiTurk design philosophy: An analogy](wiki/Foreword#understanding-the-psiturk-design-philosophy-an-analogy)
  - [What is Mechanical Turk?](wiki/Foreword#what-is-mechanical-turk)
  - [What is psiTurk?](wiki/Foreword#what-is-psiturk)
  - [How do I host a psiTurk experiment?](wiki/Foreword#how-do-i-host-a-psiturk-experiment)
  - [Do I have to learn to code?](wiki/Foreword#do-i-have-to-learn-to-code)
  - [[What common issues arise?]]
- [[Getting psiTurk installed on your computer]]
   - [Requirements](wiki/Getting-psiTurk-installed-on-your-computer#requirements)
   - [Install steps](wiki/Getting-psiTurk-installed-on-your-computer#installation-steps)
   - [System-specific notes](wiki/Getting-psiTurk-installed-on-your-computer#system-specific-notes)
      - [Mac](wiki/Getting-psiTurk-installed-on-your-computer#mac-os-x)
      - [Linux](wiki/Getting-psiTurk-installed-on-your-computer#linux)
      - [Windows](wiki/Getting-psiTurk-installed-on-your-computer#windows)
      - [Cloud (Experimental)](wiki/Getting-psiTurk-installed-on-your-computer#wiki-cloud)
- [[Getting setup with Amazon Mechanical Turk]]
   - [[Obtaining AWS credentials]]
   - [[Creating a AMT Requester account]] 
   - [[Linking funds]]
- [[Quickstart]]
- [[Step-by-step tutorials]]
  - [[Getting up and running with the basic Stroop task]]
  - [[Decomposing the Stroop task]]
- [[Anatomy of a project]]
    - [[config.txt]]
    - [[participants.db]]
    - [[server.log]]
    - [[exp.html]]
    - [[task.css]]
    - [[psiturk.js]]
    - [[task.js]]
    - [[utils.js]]
- [[Recording and saving data]] (Doug)
- [[Crediting participants]] (Jay)
  - [[Via dashboard]]
  - [[Via AMT site]]
  - [[How much should I pay?]]
- [[Basics and/or references on external libraries]]
  - [[JQuery]]
  - [[Underscore]]
  - [[Backbone]]
- [[FAQ]]

API Reference
====================

- [[psiTurk API]]
   * [Creating the psiTurk object](wiki/Javascript-api#creating-the-psiturk-object)
   * [psiturk.taskdata](wiki/Javascript-api#psiturktaskdata)
   * [psiturk.preloadPages](wiki/Javascript-api#psiturkpreloadpagespagelist)
   * [psiturk.getPage](wiki/Javascript-api#psiturkgetpagepagename)
   * [psiturk.showPage](wiki/Javascript-api#psiturkshowpagepagename)
   * [psiturk.preloadImages](wiki/Javascript-api#psiturkpreloadimagesimagelist)
   * [psiturk.recordTrialData](wiki/Javascript-api#psiturkrecordtrialdataarray)
   * [psiturk.recordUnstructuredData](wiki/Javascript-api#psiturkrecordunstructureddatafield-value)
   * [psiturk.saveData](wiki/Javascript-api#psiturksavedatacallbacks)
   * [psiturk.finishInstructions](wiki/Javascript-api#psiturkfinishinstructions)
   * [psiturk.teardownTask](wiki/Javascript-api#psiturkteardowntask)
- Routes
   * [[/inexp]]
   * etc...