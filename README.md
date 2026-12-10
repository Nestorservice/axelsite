# AxelSite

Site statique de présentation d’un développeur web. La page regroupe le profil, l’expérience, la formation et les compétences dans un CV en français. Aucun serveur applicatif ni compilation n’est nécessaire pour consulter la page.

## Aperçu local

Servez la racine du dépôt en HTTP plutôt que d’ouvrir le fichier en `file://`. Par exemple, avec Python installé :

```sh
python -m http.server 8000
```

Ouvrez ensuite `http://localhost:8000/`.

## Fichiers principaux

- `index.html` : page du CV.
- `axel.css` : styles de la page.
- `manifest.json` et `service-worker.js` : fichiers de configuration PWA et de mise en cache.

Les chemins du manifeste et du cache supposent un hébergement à la racine. Vérifiez-les avant de déployer sous un sous-chemin. L’installation PWA et le mode hors ligne n’ont pas été testés.
