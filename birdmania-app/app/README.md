# Install Git LFS to be able to pull checkpoint.pt file

```
sudo apt update

sudo apt install git-lfs -y

git lfs install


# Check installation

git lfs version


# Pull the large file

git lfs pull

```

# Audio file to test the app

Download the audio file at this link : https://1drv.ms/u/c/80337011e1bfa3fc/IQCaEygmU6oKRpWMsiFlkl1nAfoiDh2potSM4SSqcyx13Wo?e=JYtjjR 

# Launch without Docker (local test for example)

Install conda

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

bash Miniconda3-latest-Linux-x86_64.sh
```

Create and activate environment

```
conda env create -f environment.yml

conda activate bird
```


Launch Flask app

```
export FLASK_APP=app.py

# Go into app folder
cd birdmania-app/app

flask run --host 0.0.0.0 --port 5000
```

Test with localhost:5000

# With Docker

To Launch birdmania app:
```
cd birdmania-app/app

docker build . -t birds:latest
```
```
docker run -p 5000:5000 birds
```

# Push to GCP Cloud Run

In the following commands, always replace PROJECT_ID with your GCP project id.

Install gcloud CLI

https://cloud.google.com/sdk/docs/install?authuser=1#linux 


```
# Create artifact registory repo

gcloud artifacts repositories create birdmania-docker-repo --repository-format=docker \
    --location=us-west1 --description="Docker repository" \
    --project=PROJECT_ID


# Configure repo

gcloud auth configure-docker us-west1-docker.pkg.dev


# Create tag for Docker image

docker tag birds:latest \
us-west1-docker.pkg.dev/PROJECT_ID/birdmania-docker-repo/birds-image:tag1


# Push

docker push us-west1-docker.pkg.dev/PROJECT_ID/birdmania-docker-repo/birds-image:tag1


# Deploy

gcloud run deploy birds-app \
  --image us-west1-docker.pkg.dev/PROJECT_ID/birdmania-docker-repo/birds-image:tag1 \
  --platform managed \
  --region europe-west1 \
  --allow-unauthenticated \
  --port 5000 \
  --memory 2Gi \
  --cpu 2
```
