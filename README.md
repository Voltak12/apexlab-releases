# Apex Lab : mises à jour

Ce dépôt ne contient que les installateurs Windows d'Apex Lab, jamais le code.

L'appli lit `latest.json` (version, taille, empreinte SHA-256, morceaux), télécharge les morceaux
du dossier `vX.Y.Z/`, les assemble, vérifie l'empreinte, puis installe la mise à jour en silence
à sa fermeture. Les morceaux font 45 Mo au plus, car GitHub refuse les fichiers de plus de 100 Mo.
