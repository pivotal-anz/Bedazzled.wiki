Chaos Lemur is a tool that uses BOSH to randomly kill VMs hosting PCF and related components (including BOSH-deployed services).

It is useful to demonstrate the resilience of PCF in real-time.

More information about it is here: [https://github.com/strepsirrhini-army/chaos-lemur](https://github.com/strepsirrhini-army/chaos-lemur)

To use it as part of the Ultimate Demo, follow these steps:

1. Clone Chaos Lemur locally and customise the `manifest.yml` file to add environment variables as follows:

    ```
    env:
        DRYRUN: <true or false>  
        AWS_ACCESSKEYID: <your AWS KEYID>
        AWS_SECRETACCESSKEY: <your AWS Secret Access Key>
        DIRECTOR_HOST: <IP of Microbosh>
        DIRECTOR_USERNAME: <BOSH Director username (from tab in OpsMan)>
        DIRECTOR_PASSWORD: <BOSH Director password (from tab in OpsMan)>
     ```
2. Do a `cf push` into PCF

3. The app creates its own password on startup - you need to get this from the logs as follows:

    `cf logs chaos-lemur --recent|grep "default security password:"`

    Note it down for use in later steps

4. Check the status of Chaos Lemur:

    `curl -X GET -u user http://chaos-lemur.pcf-demo.com/state`

    _**note you will be prompted to enter your password from step#3._

5. Set the logs to tail in another console window so that you can show Chaos Lemur doing things:

    `cf logs chaos-lemur`

6. Execute an immediate destroy of some of the environment (selected automatically by Chaos Lemur):

    `curl -X POST -u user http://chaos-lemur.pcf-demo.com/chaos -d '{ "event": "DESTROY" }' -H "Content-Type: application/json"`

    _**note you will be prompted to enter your password from step#3._

### Usage Notes

A. Remember that the job runs all the time - so if you don't want the unexpected, do a `cf stop chaos-lemur`

B. When you run the DESTROY API call, the selection routine may not choose any VMs - so you might need to run it a few times to get a "hit".

