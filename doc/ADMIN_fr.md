# Administration d'OpenShorts

## Prérequis et réalité matérielle

- **amd64 uniquement** (mediapipe ne publie pas de wheel aarch64 pour la version épinglée).
- **~4 Go d'espace disque libre** pour le venv + les builds node, plus le modèle Whisper (~0,5–3 Go selon la taille). `ram.build` culmine vers 3 Go pendant l'installation.
- Uniquement CPU : comptez **5–8 minutes de traitement par 8 minutes de vidéo source** (estimation de l'amont).
- Le point d'accès LLM doit être joignable **depuis le serveur**, pas depuis votre navigateur. Un Ollama local sur une autre machine fonctionne ; un Ollama seulement sur votre portable, non.
- Doit être installé à la **racine d'un domaine** (chemin `/`). Les téléversements passent par le SSO YunoHost ; installez donc avec un groupe d'autorisation dont vous faites partie.

## Questions à l'installation

| Question | Remarques |
|---|---|
| URL de base du LLM | Point d'accès compatible OpenAI, p. ex. `http://ollama:11434/v1`. Laisser vide pour utiliser uniquement Gemini. |
| Modèle LLM | Nom du modèle sur ce serveur (p. ex. `qwen2.5:14b`). |
| Clé API LLM | Uniquement si le serveur en exige une. |
| Clé API Gemini | Optionnelle ; nécessaire pour le choix de mise en page et les vidéos silencieuses. |
| Modèle Whisper | `small` par défaut (~1 Go de RAM en int8) ; `medium`/`large-v3` exigent plus. |

## Correctifs locaux (vs. l'amont)

Ce paquet n'est pas l'amont original ; il porte des écarts délibérés qui survivent aux mises à jour. À chaque changement du commit source épinglé, revérifiez chacun d'eux :

- `patches/main.patch` — la transcription des audios longs est découpée par intervalles aux silences VAD (`TRANSCRIBE_SPAN_MINUTES`, 20 par défaut). L'amont calcule le spectrogramme log-Mel de tout le fichier en un seul appel STFT : les téléversements de plusieurs heures montaient à 7–9 Go et l'OOM killer du noyau tuait le service (entraînant parfois MariaDB avec lui). Associé à `MemoryMax=10G` dans l'unité systemd.
- Correctifs sed de `scripts/install`/`scripts/upgrade` — plafond de téléversement de 4 Go (backend + libellé d'interface + taille du corps nginx ; le plafond du plan Cloudflare s'applique d'abord derrière un proxy), et le correctif de garde des clés pour qu'un LLM local compatible OpenAI n'exige aucune clé Gemini/Upload-Post.

## Premiers pas après l'installation

1. Connectez-vous via le SSO et ouvrez **Clip Generator**.
2. Soumettez d'abord une vidéo courte (1–2 min) — elle exerce toute la chaîne (téléchargement → transcription → choix du moment viral par le LLM → recadrage → sous-titres) pour quelques minutes CPU.
3. Vérifiez que le journal du job montre la transcription qui passe ; cela prouve que le modèle Whisper et le point d'accès LLM sont tous deux sains.
4. Les jobs sont traités un à un sur CPU — ne lancez pas un marathon en file d'attente.

## Ports

| Usage | Variable | Défaut | Exposée publiquement ? |
|---|---|---|---|
| Backend FastAPI (uvicorn) | `__port_main__` | 24682 | Non — loopback uniquement, atteint via nginx |
| Service de rendu Remotion | `__port_render__` | 3101 | Non — loopback uniquement ; nginx proxifie `/render/` et `/output/` vers lui |

Aucun de ces ports n'est publié dans le pare-feu. Les deux écoutent sur 127.0.0.1.

## Réglages courants

Les clés et les modèles vivent dans les réglages de l'app ; le fichier env (`/var/www/__APP__/env`, mode 600) est généré depuis eux :

```
yunohost app setting __APP__ gemini_api_key -v "AIza..."
yunohost app setting __APP__ whisper_model  -v "medium"
```

Régénérez l'env + redémarrez après modification :

```
yunohost app upgrade __APP__ -u /var/www/__APP__ --no-safety-backup   # ou :
sed -i 's/^WHISPER_MODEL=.*/WHISPER_MODEL=medium/' /var/www/__APP__/env && systemctl restart __APP__
```

Réglages CPU dans le même fichier : `WHISPER_DEVICE`, `WHISPER_COMPUTE` (`int8` par défaut), `FFMPEG_ENCODER` (`x264` ; mettez `auto` si vous ajoutez un GPU).

## Mises à jour

`yunohost app upgrade __APP__` ne retélécharge l'archive amont épinglée que si vous mettez à jour depuis une **URL d'app personnalisée** pointant vers un commit plus récent du paquet. Le venv et les builds node sont reconstruits en place (accès réseau pip/npm nécessaire) ; les jobs, téléversements et caches de modèles survivent — ils vivent dans le répertoire de données.

## Données et identité

- `__DATA_DIR__` contient `output/` (tous les jobs et clips), `uploads/`, et `.cache/huggingface` (poids Whisper). Sauvegardé avec l'app.
- `install_dir/env` (clés) et les deux unités systemd sont également sauvegardés.
- Le venv et node_modules ne sont **pas** sauvegardés — la restauration les reconstruit.
- `output/` et `uploads/` sont des liens symboliques depuis le répertoire d'installation vers le répertoire de données ; l'app écrit à travers eux.

## Dépannage

| Symptôme | Cause et correctif |
|---|---|
| Le job échoue à « moment detection » avec une erreur de connexion | Le point d'accès LLM n'est pas joignable **depuis le serveur** (l'accès navigateur est hors sujet). `curl -s $LLM_BASE_URL/models` en root ; corrigez le pare-feu/DNS ou mettez `llm_base_url` à une adresse que la machine peut router. |
| Le job échoue instantanément, le journal mentionne `response_format`/JSON | Les anciens serveurs compatibles OpenAI rejettent le mode schéma JSON strict ; l'app réessaie automatiquement en `json_object`. Si cela échoue encore, choisissez un modèle qui suit les instructions JSON (p. ex. un modèle d'instruction Qwen/Llama ≥ 8B). |
| Les clips `/videos/...` renvoient 404 après une restauration | Les répertoires de jobs ont été archivés mais la restauration est antérieure au correctif de liens symboliques de ce paquet — vérifiez que `ls -l /var/www/__APP__/output` pointe vers `__DATA_DIR__/output`, puis `systemctl restart __APP__ __APP__-render`. |
| Le tableau de bord se charge, les appels API renvoient 502 | `systemctl status __APP__` — généralement le venv a été interrompu en pleine installation. Relancez `yunohost app upgrade __APP__` pour finir l'installation pip. |
| Le rendu (Remotion) échoue avec une erreur de téléchargement du navigateur | Le moteur de rendu télécharge un Chromium sans interface sous `HOME=__DATA_DIR__` au premier rendu. Machine hors ligne : pré-approvisionnez `__DATA_DIR__/.remotion/`, ou autorisez le trafic sortant une fois. |
| OOM de Whisper (job tué, oom-kill dans dmesg) | Descendez `WHISPER_MODEL` à `small`/`base` ou gardez `WHISPER_COMPUTE=int8`. |
| Erreur 413 au téléversement | `client_max_body_size` de nginx est 2048M ; fichiers plus gros → téléversez par scp dans `__DATA_DIR__/uploads/` et choisissez « local file » — ou augmentez le plafond dans `/etc/nginx/conf.d/<domain>.d/__APP__.conf`. |
| Pression mémoire pendant un job | Torch + Whisper + YOLO se chevauchent pendant les ~60 premières secondes d'un job. Réduisez le plus gros détenteur RSS (`ps aux --sort=-rss`) plutôt que de tuer le job en plein rendu. |
