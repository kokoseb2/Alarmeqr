
# Alerte QR Pushover

Ce petit projet Flask permet de recevoir une alerte Pushover lorsqu'un QR code est scanné.
Il inclut une protection de 5 minutes entre deux alertes.

## Déploiement

1. Importer ce dépôt sur GitHub
2. Créer un nouveau Web Service sur [https://render.com](https://render.com)
3. Configurer :
   - Build command : pip install -r requirements.txt
   - Start command : python app.py
   - Port : 10000
