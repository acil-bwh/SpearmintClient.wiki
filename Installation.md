SpearmintClient is a light front-end to execute Spearmint locally or on a server and report the summary results on a SpearmintServer.

In order to run spearmint locally (this option is preferred if you plan to run parallel Spearmint Experimient), you need to have a local spearmint installation.

## Installing Spearmint locally

1. Make sure that spearmint is not installed
`sudo pip uninstall spearmint`

2. Install spearmint
`sudo pip install git+https://github.com/acil-bwh/Spearmint.git@develop`

3. Update the mongoDB server URI by setting up the DB_ADDRESS constant in spearmint/__init__.py 

   The mongoDB server offered by our online web service is: 

         DB_ADDRESS = 'spmint.chestimagingplatform.org:27017'

4. Install SpearmintClient

``sudo pip install git+https://github.com/acil-bwh/SpearmintClient.git``

## Example

To run spearmint algorithm locally, you can specify additional option ‘run_mode’ while creating Experiment, for example:

``scientist = SpearmintClient.Experiment(name="branin_tuner",access_token=access_token, run_mode='local') # default run_mode = ‘local’ if not specified``

You can find more details about this example [here](https://github.com/acil-bwh/SpearmintClient/blob/master/tune_branin_example.py) 