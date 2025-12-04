# Exemple corrigé
FROM python:3.7-slim

WORKDIR /app

# Installer les dépendances système
RUN apt-get update && apt-get install -y --no-install-recommends \
    ffmpeg \
    libsndfile1 \
    && rm -rf /var/lib/apt/lists/*

# Installer les dépendances Python
RUN pip install --no-cache-dir \
    numpy==1.19.2 \
    librosa==0.8.0 \
    flask==1.1.2 \
    "jinja2<3.1" \
    boto3==1.16.6 \
    itsdangerous==1.1.0 \
    werkzeug==1.0.1 \
    pywebaudioplayer==0.0.5 \
    torch==1.6.0+cpu \
    torchvision==0.7.0+cpu \
    torchaudio==0.6.0 -f https://download.pytorch.org/whl/torch_stable.html

# Copier le code de l'application
COPY . .

# Exposer le port Flask (optionnel)
EXPOSE 5000

# Commande pour démarrer l'app
CMD ["python", "app.py"]