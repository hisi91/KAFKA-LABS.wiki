# Welcome to the KAFKA ADMIN LABS!
Afin de bien préparer votre envirenement de travail, veuillez suivre les instructions suivantes:


1 - Se connecter sur le lien de NEOSOFT TRAINING: https://apache-kafka.formations.neosoft-training.fr:


<img width="960" height="412" alt="Capture d’écran 2026-04-16 à 22 05 51" src="https://github.com/user-attachments/assets/d1b28190-8c3c-4d3b-9235-137c1e031ebd" />


2 - Puis sur IDE, et entrer le mot de passe reçu par mail:


<img alt="Capture d’écran 2026-04-16 à 22 13 10" src="https://github.com/user-attachments/assets/0f149e50-a1c6-4214-a986-0183598aabc8" />


3 - Une fois sur l'IDE, veuillrez lancer suivre les instructions suivante pour preparer votre envirenement de travail pour les prochaine lab:


<img alt="Capture d’écran 2026-04-16 à 22 19 39" src="https://github.com/user-attachments/assets/c497417a-b292-4dfc-83d2-ac9e13015279" />


```bash
# aller sur le home de user coder
cd 

# telecharger les 2 fichiers
wget https://raw.githubusercontent.com/hisi91/KAFKA-LABS/refs/heads/main/setup/template/01_setup.sh
wget https://raw.githubusercontent.com/hisi91/KAFKA-LABS/refs/heads/main/setup/template/02_playbook.yml

# modifier les droits sur le fichier 01_setup.sh
chmod +x 01_setup.sh
./01_setup.sh

# vous devez voir la ligne suivante à la fin: 
[OK]    Toutes les étapes sont complètes.
```

**Vous pouvez maintenant se conneceter sur votre VM de travail:**

```bash
sudo ssh -i /home/coder/formation/.ssh/id_rsa ubuntu@ADRESSE_IP
```