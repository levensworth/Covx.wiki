# Cov-x attempts to be an alternative fast test for covid-19.

### Important note:
Covid-19 can present itself in 2 ways. Those who do not present any kind of symptoms and those who do. 
For those who do have symptoms, a new classification emerges. Where more that 80% of symptomatic cases of covid-19 develop some level of pneumonia. As medical research group showed at RSNA papers in March 2020, the covid-19 induced pneumonia presents itself homogeneously in both lungs. This is the key factor to sort out normal pneumonia from covid-19 induced one.

Cov-x attempts to achieve a high accuracy and reliable way to detect those cases with minimum cost and effort from hospitals.

## Code Structure:
This repo hosts both, back-end server and ai-tools needed for model developments. 
* `app` folder contains all code related to the Flask back-end server.
* `ai-tools` folder contains all code related to model testing and development.
* `serve_model.sh` is use to create a docker instance based on the Tensorflow docker image, it hosts the model and expose an http rest endpoint.
* `start_docker.sh` is use to create a docker instance based on flask.

### obs:
 Please, use virtualenvs to keep module dependency at minimum.
