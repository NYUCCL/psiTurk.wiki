Perhaps the best way to learn about **psiTurk** is to go through the steps of configuring and running an experiment.  This tutorial will take you through the steps required to run the basic Stroop experiment that ships default with **psiTurk**.  This project can be a great starting place for developing your own experiment.

This guide assumes that you have already successfully [installed **psiTurk**](wiki/Getting-psiTurk-installed-on-your-computer).

### Background

The Stroop effect is the finding that people show interference from reading while naming the font color of words.  The task is used to suggest that reading has become a highly "automatic" cognitive skill.  You can read more about the Stroop task [here](http://en.wikipedia.org/wiki/Stroop_effect).  This guide won't comment much on the psychology of it, rather focusing on the technical aspect of running such an experiment online that consists of a sequence of trials and which records response time and keypresses.

### Load the demo code

The first step is to obtain the archive of code and resources specific to the Stroop demo.  For most experiments you can download an archive from the **psiTurk** [experiment exchange](http://psiturk.org/ee).  However, the stroop demo comes bundled within the `psiturk` command line tool.

First create a new folder on your computer to hold the files:

```shell
$ mkdir stroop
$ cd stroop
```

Next use the `psiturk-setup-example` command to place fresh copies of the files into this folder:

```shell
$ psiturk-setup-example
```

afterward you should have the following listing of files in your project's directory:

```shell
$ ls -la
total 16
drwxr-xr-x   7 gureckis  staff   238 Oct 18 22:05 .
drwx------  47 gureckis  staff  1598 Oct 18 22:05 ..
-rw-r--r--   1 gureckis  staff   748 Oct 18 22:05 config.txt
drwxr-xr-x   7 gureckis  staff   238 Oct 18 22:05 static
drwxr-xr-x  14 gureckis  staff   476 Oct 18 22:05 templates
```

### Launch the dashboard

Next, following the [**psiTurk** philosophy](wiki/Foreword#understanding-the-psiturk-design-philosophy-an-analogy), begin to "replay" the experiment by running `psiturk` in the current folder:

```
$ psiturk
```

This should launch the default web browser on your computer and open the [[dashboard]].  

If this is your first time running this experiment, you will be asked to enter your [AWS credentials](wiki/Obtaining-AWS-Credentials) (i.e., your personal access key and secret access key):

[[images/dashboard-AWSConfirm.png]]

If you are not planning to run this experiment with actual AMT workers, you can skip this step for
now by pressing "Proceed without login."  However, before you try to run the experiment or test the code on Amazon Mechanical Turk you will need to correctly fill out this information.

### Configure the experiment

The dashboard provide many useful configuration options and provides information about your current account balance with Amazon, your currently posted hits, etc...    In particular, along the left panel you can
configure

1. Your AWS creditials
2. The location of your database (e.g., if you choose to use a remote SQL databased instead of the local sqllite approach which is selected by default)
3. Options for the experiment server (e.g., the port number)
4. Options for the HIT that you will post to AMT
5. Info about the experiment (number of conditions, etc...)

[[images/dashboard-overview.png]]

Incidentally, all of these options are also directly editable in plain text via the [[config.txt]] file which was created when you ran `psiturk-setup-example`.  It is good practice to shutdown the dashboard by pressing `cntl-c` before editing the config file to avoid conflicts.

To step through the interface a bit, the first option along the left bar is the "dashboard" which gives an overview of your current account balance on AMT, currently available HITs, etc...  This will be described in more detail below.

The "AWS Info" option allows you to set or change your AWS credentials.

The "Database" option lets you configure where **psiTurk** should store the data from your experiment.  By default the system uses a local [SQLite](http://en.wikipedia.org/wiki/SQLite) database.  This will be written to a file in your current project directory called 'participants.db' (another option you can configure) which is created when you first run `psiturk` in the folder.  

SQLite is a light-weight database solution and is fine for local testing but may not be ideal for 
running live on AMT.  In particular, SQLite does not allow concurrent access to the database, so if the locks work properly, simultaneous access (say, from multiple users submitting their data
at the same time) could destabilize your database. In the worst (unlikely)
scenario, the database could become corrupted, resulting in data loss.  Thus, we ultimately recommend recommend using a deployment-robust database solution such as [MySQL](http://www.mysql.org) or [PostgreSQL](http://www.postgresql.org).  See [[Databases]] for more information.

For the purposes of this tutorial, however, the default SQLite database will be ok.

Continuing with the dashboard interface, the "Server" option allows you to configure the **Experiment server** (see [[Types of Server Processes]]).  This is the server that your participants will access when running the experiment.  You can customize the port number and other various options about your experiment here.

The "HIT Config" option configures how your [HIT](Foreword#what-is-mechanical-turk) will appear to participants when they are browsing possible jobs to perform.  This includes the title of your task, a short description, keywords, the actual URL that you want to direct participants to (this should ultimately match what you configure under the "Server" options), as well as things like how long each HIT should be available for and what the worker requirements should be like.

The "Expt Info" option lets you configure other options about your experiment.  This includes the cover version (a number that will be stored with your data file and may be helpful in remembering which version of your task the participants actually saw), the number of experimental conditions and counterbalancing conditions (taking advantage of **psiTurk**'s built-in method of randomly assigning participants to conditions as well as if you want to provide a debriefing afterward.

  

- Setup
  - Set URL, title, duration, ect.
- Launch in sandbox (for debugging)
- Check HIT at workersandbox.mturk.com
- Run self in experiment
- Export data in dashboard
- Show how to pay self
- Finally, show how to run live on AMT