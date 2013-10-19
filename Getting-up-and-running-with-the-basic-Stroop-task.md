Perhaps the best way to learn about **psiTurk** is to go through all the steps of configuring and running an experiment.  This tutorial will take you through the steps required to run the basic Stroop experiment that ships default with **psiTurk**.  This project can be a great starting place for developing your own experiment.

This guide assumes that you have already successfully [installed **psiTurk**](wiki/Getting-psiTurk-installed-on-your-computer).

### Background

The Stroop effect is the finding that people show interference from reading and naming colors.  The task is used to suggest that reading has become a highly automatized skill.  You can read more about the Stroop task [here](http://en.wikipedia.org/wiki/Stroop_effect).  This guide won't comment much on the psychology of it, rather focusing on the technical aspect of running such an experiment online.

### Load the demo code

The first step is to obtain the archive of code and resource specific to the Stroop demo.  For most experiments you can download an archive from the **psiTurk** [experiment exchange](http://psiturk.org/ee).  However, the stroop demo comes bundled within the `psiturk` command line tool.

First create a new folder on your computer to hold the files:

```shell
$ mkdir stroopdemo
$ cd stroopdemo
```

Next use the `psiturk-setup-example` command to place fresh copies of the files into this folder:

```shell
$ psiturk-setup-example
```

afterward you should have the following listing of files:

```shell
$ ls -la
total 16
drwxr-xr-x   7 gureckis  staff   238 Oct 18 22:05 .
drwx------  47 gureckis  staff  1598 Oct 18 22:05 ..
-rw-r--r--   1 gureckis  staff   748 Oct 18 22:05 config.txt
-rw-r--r--   1 gureckis  staff  3072 Oct 18 22:05 participants.db
-rw-r--r--   1 gureckis  staff     0 Oct 18 22:05 server.log
drwxr-xr-x   7 gureckis  staff   238 Oct 18 22:05 static
drwxr-xr-x  14 gureckis  staff   476 Oct 18 22:05 templates
```

### Launch the dashboard

Next, following the [**psiTurk** philosophy](wiki/Foreword#understanding-the-psiturk-design-philosophy-an-analogy), "play" the experiment by running `psiturk` in the current folder.

```
$ psiturk
```

This should launch your default webbrowser and open the [[dashboard]].  

If this is your first time running this experiment, you will be asked to enter your [AWS credentials](wiki/Obtaining-AWS-Credentials) (i.e., your personal access key and secret access key). 

If you are not planning to run this experiment with actual AMT workers, you can skip this step for
now by pressing "Proceed without login."

### Configure the experiment

The dashboard provide many useful configuration options (incidently, all of these features are also directly editable via the [[config.txt]] file).
- Setup
  - Set URL, title, duration, ect.
- Launch in sandbox (for debugging)
- Check HIT at workersandbox.mturk.com
- Run self in experiment
- Export data in dashboard
- Show how to pay self
- Finally, show how to run live on AMT