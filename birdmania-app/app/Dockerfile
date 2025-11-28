# Base image Miniconda
FROM continuumio/miniconda3

# Définir le répertoire de travail
WORKDIR /app

# Copier le projet et l'environnement.yml
COPY environment.yml /app/environment.yml
COPY . /app

# Créer l'environnement Conda à partir du environment.yml
RUN conda env create -f environment.yml

# Rendre l'environnement 'bird' actif par défaut
SHELL ["conda", "run", "-n", "bird", "/bin/bash", "-c"]

# Exposer le port
EXPOSE 5000

# Définir variable d'environnement Flask
ENV FLASK_APP=app.py

# Commande par défaut
ENTRYPOINT ["conda", "run", "--no-capture-output", "-n", "bird", "flask"]
CMD ["run", "--host", "0.0.0.0"]
