Perhaps the best way to learn about **psiTurk** is to go through all the steps of configuring and running an experiment.  This tutorial will take you through the steps required to run the basic Stroop experiment that ships default with **psiTurk**.  This project can be a great starting place for developing your own experiment.

This guide assumes that you have already successfully [installed **psiTurk](wiki/Getting-psiTurk-installed-on-your-computer).

### Background

The Stroop effect is the finding that people show interference from reading and naming colors.  The task is used to suggest that reading has become a highly automatized skill.  You can read more about the Stroop task [here](http://en.wikipedia.org/wiki/Stroop_effect).  This guide won't comment much on the psychology of it, rather focusing on the technical aspect of running such an experiment online.

### Load the demo code

The first step is to obtain the archive of code and resource specific to the Stroop demo.  For most experiments you can download an archive from the **psiTurk** [experiment exchange](http://psiturk.org/ee).  However, the stroop demo comes bundled within the `psiturk` command line tool.

First create a new folder on your computer to hold the files:

```shell
$ mkdir stroopdemo
$ cd stroopdemo
```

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