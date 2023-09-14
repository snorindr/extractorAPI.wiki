# Set Up
## Development server
During development, the API can be run on the development server provided by Flask through the `run` command. By default, the app is run on `port 5000`.
The development server is intended to be used during local development and is not secure or efficient enough to be used in production. 
## Production server
In production, we use **Gunicorn** to serve the application.

To install Gunicorn:
- In the application folder, activate the environment
- `pip install gunicorn`
- `gunicorn==20.1.0` added in `requirements.txt`

Run with command `gunicorn -w 4 -b 0.0.0.0:5000 'run:app'`. The API runs on **port 5000** but we can choose a different port by modifying the command.
The command was added to the **service script** for it to be automatically launched with Celery when starting the service.

# GPU
## extractorAPI on a GPU
For the API to be deployed on a GPU, the app must installed on an user account on the GPU following the instructions available in the [README](https://github.com/jnorindr/extractorAPI) of extractorAPI.
**Redis** needs to be installed on the remote server.
`sudo` **rights** are necessary to **launch the service**.

## Service
A script is created in the repository of the API to **launch both Celery and Flask** in the **Python environment** in which the requirements were installed:
```
#! /bin/bash

cd <path-to-repository>/extractorAPI

source <path-to-repository>/extractorAPI/venv/bin/activate

celery -A app.app.celery worker -B -c 1 --loglevel=info &

sleep 5

gunicorn -w 4 -b 0.0.0.0:5000 'run:app' &

wait
```
A **service** can be created to call the script.

The `sudo` rights allow user to launch or interrupt the API through the command `sudo systemctl start <service-name>` or `sudo systemctl stop <service-name>`. To check if the API is running, `systemctl status <service-name>`.
Redis must be running on the GPU.

# Updating the API after deployment
To update the application after its deployment, modifications to the code can be made on the local computer and pushed on the [GitHub repository](https://github.com/jnorindr/extractorAPI). 

Modifications must be made and pushed on any development branch and a pull request must be opened before merging with the ```main``` branch, used in production.
From the extractorAPI repository on the GPU, the commits can be pulled from the main branch to **update the deployed application**. 

The service must be restarted after the pull with the `systemctl` commands.
# Sending requests to the deployed API
URL for diagram detection:
`http://<url>:5000/run_detect`

To send a list of manifest URL:
`curl -X POST -H "X-API-Key: <api-key>" -F url_file=@[filename] http://<url>:5000/detect_all`