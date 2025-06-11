# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

Afin de rendre le service accessible, on emploiera les VPS fournis par l'EPHEC dans le cadre du cours de ADMIN !

## 2. Technique de déploiement

On va créer des services SYSTEMD qui se lanceront au démarrage du serveur et en arrière plan !

Pour le backend: /etc/systemd/system/<votrefichier>.service
```systemd
[Unit]
Description=GTB_BACKEND
After=network.target

[Service]
User=debian
Group=users
WorkingDirectory=/home/$USER/getTheBeer/backend
Environment="PATH=/home/$USER/getTheBeer/backend/venv/bin"
ExecStart=/home/$USER/getTheBeer/backend/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000

Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Pour le frontend: /etc/systemd/system/<votrefichier>.service
```systemd
[Unit]
Description=GTB_FRONTEND
After=network.target

[Service]
User=debian
Group=users
WorkingDirectory=/home/$USER/getTheBeer/frontend
ExecStart=npm run dev

Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

## 3. Automatisation (CI/CD)
Il suffit d'activer les services via:
```bash
sudo systemctl enable --now <votrefichierbackend>
sudo systemctl enable --now <votrefichierfrontend>
```

Les scripts ont été configurés pour redémarrer en cas de problème, mais suite à nos essais, le service n'a plus jamais crash depuis le déploiement dernier