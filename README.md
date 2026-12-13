# ML workflow for Scones Unlimited on Amazon SageMaker

An image classifier deployed as an AWS pipeline, built for the Udacity machine learning nanodegree. The model tells bicycles from motorcycles, which is the routing decision the delivery company in the brief needs.

## How it fits together

1. The notebook downloads CIFAR-100, keeps only the bicycle and motorcycle images, uploads them to S3, trains a SageMaker image classification model and deploys it to an endpoint.
2. Three Lambda functions sit in front of the endpoint:
   - `serialize.py` takes the S3 bucket and key from the Step Functions event, downloads the image and base64 encodes it.
   - `classify.py` calls the SageMaker endpoint with that image and puts the inferences back in the event.
   - `Filter_Inferences.py` lets the event through if any inference is at or above 0.93, and otherwise fails the step.
3. `stepfunction.json` is the state machine that chains the three, with retries on the Lambda invocations.

## What is in here

- `starter.ipynb` - the notebook: data preparation, S3 upload, training, endpoint deployment, endpoint invocation
- `serialize.py`, `classify.py`, `Filter_Inferences.py` - the Lambda functions
- `stepfunction.json` - the state machine definition
- `starter.html` - the notebook exported with outputs
- `captured_data/`, `*.jsonl` - captured inference data from the endpoint
- `LICENSE` - MIT

## Running it

You need an AWS account with SageMaker and Lambda permissions, and a SageMaker Studio or notebook instance with the `Python 3 (Data Science)` kernel. The notebook was written on an `ml.t3.medium` instance.

1. Run `starter.ipynb` top to bottom. It creates the S3 bucket, uploads the filtered CIFAR-100 data, trains the model and deploys the endpoint.
2. Copy the three Lambda functions into Lambda, replacing the endpoint name in `classify.py` with yours.
3. Import `stepfunction.json` as a state machine, replacing the Lambda ARNs with your own.
4. Start an execution with an S3 bucket and key for the image you want classified.

## What is rough

- Endpoint names and Lambda ARNs are hardcoded, so the repo does not run as-is on another account.
- The notebook keeps the `## TODO: fill in` comments from the exercise, which makes it read like a worksheet rather than a finished project.
- The 0.93 threshold is a guess at a sensible cut-off, not something I measured against a labelled sample.

## Note

The project brief and the starter notebook are Udacity's. The data preparation, the Lambda functions and the state machine are mine. No license is asserted over the course material.
