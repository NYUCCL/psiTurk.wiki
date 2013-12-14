Explore **psiTurk** with eight easy steps:

  1. Sign up for an AWS account, available [here](http://aws.amazon.com/).
  2. Sign up for a Mechanical Turk requester account, available [here](https://requester.mturk.com/).
  3. In a terminal, install **psiTurk** by typing `sudo pip install psiturk` (see [installation instructions](Getting-psiTurk-installed-on-your-computer) for details).
  4. To use our demo experiment issue the command `psiturk-setup-example` then change into the newly created directory using `cd psiturk-example`.
  5. Edit the `config.txt` as appropriate for your installation.  In particular enter your AWS credentials as the top of the file.  You might also want to change the `host` variable under `Server Parameters` to your local ip address (default value is localhost which is only good for local testing).
  6. Start the interactive shell by typing `psiturk` on the commandline.  
  7. To launch the experiment server, type `start-server`. 
  8. Type `debug` to launch the **psiTurk** demo experiment in a new browser window.