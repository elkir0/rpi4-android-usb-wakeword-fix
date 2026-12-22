# rpi4-android-usb-wakeword-fix

Correctif expérimental pour micro USB mono, Voice Match et « Hey Google » sur Raspberry Pi 4, lié à une seule
build : KonstaKANG LineageOS 23.2 / Android 16 du 20 mai 2026. Le dépôt contient le patch source, les
installateurs TWRP, le service de routage et la documentation (en français), pas les binaires.

Dépôt public : aucun nom de machine, adresse, chemin personnel ni numéro de série. Les exemples utilisent
`SERIAL`, `IP:PORT` et `/chemin/...`.

## Commandes

```sh
gradle -p diagnostics/speech-test :app:assembleDebug --no-daemon   # helper APK ; pas de wrapper, SDK 35
APEX_PATH=/chemin/com.android.hardware.audio.rpi.apex ./scripts/build-release.sh   # ZIP dans dist/
```

- `scripts/build-release.sh` exige l'APEX corrigé exact, absent du dépôt : sans lui, seule la syntaxe est vérifiable.
  Il efface `DIST_DIR` avant d'écrire : ne pas le pointer vers un dossier existant.
- Pas de tests. Les contrôles de la CI sont dans `.github/workflows/validate.yml` et se rejouent en local.

## Pièges

- `recovery/*/META-INF/com/google/android/update-binary` sont des modèles : les `@..._SHA256@` sont remplis par
  `render_template()` dans `scripts/build-release.sh`. Un nouveau marqueur s'ajoute aux deux endroits.
- Ces scripts tournent dans TWRP, et `diagnostics/audio-policy/usb-mic-runtime.sh` dans le shell d'Android : `sh`
  sans bashismes, alors que la CI ne les contrôle qu'avec `bash -n`, ou pas du tout pour le dernier.
- `diagnostics/audio-policy/usb-mic-runtime.sh` cherche dans son journal les lignes exactes `preset=1999 preferred USB result=0` et
  `preset=6 preferred USB result=0`, écrites par `RouteMic.java`. Changer ce texte casse le routage au démarrage.
- Les deux XML de `recovery/policy/` sont vérifiés par SHA-256 : un simple changement d'espace bloque la release.
- Les empreintes sont recopiées dans `scripts/build-release.sh`, `RELEASE-NOTES.md` et `docs/` (`git grep` sur leurs
  premiers caractères), ainsi que dans le dépôt compagnon `rpi-android-voice-setup`. Celle du patch est dans
  `docs/PROVENANCE-FR.md`.

## Interdits

- Ne pas affaiblir ni contourner les gardes SHA-256 des installateurs : un fichier `/vendor` d'une autre build
  peut empêcher le Pi de démarrer. Porter le correctif à une autre build = nouvelles empreintes et release
  distincte, sous un autre nom.
- Avant toute écriture dans `/vendor` : sauvegarde TWRP de `/vendor` vérifiée, et TWRP testé.
- Pas de `pkill` ni de `am force-stop` sur Google, et ne pas tuer `:interactor`. Seul le processus isolé qui
  passe les trois contrôles de `docs/VOICE-MATCH-FR.md` peut être tué. La CI refuse ces deux commandes, même en
  commentaire, dans `recovery/`, `scripts/` et `diagnostics/audio-policy/`.
- Ne pas versionner d'APEX, APK, image, enregistrement ou clé de signature. Ne jamais redistribuer l'APEX stock
  KonstaKANG, y compris dans une release.
- « Hey Google » après redémarrage n'est pas validé : ne pas l'écrire comme acquis sans un test parlé réel après
  un démarrage à froid. L'état de validation est répété dans `README.md`, `RELEASE-NOTES.md` et `docs/`.

## Où lire

- Recompiler l'APEX ou porter le patch : `docs/BUILD-FR.md`
- Installation, diagnostic, retour arrière : `docs/TUTORIEL-FR.md`
- Enrôlement Voice Match : `docs/VOICE-MATCH-FR.md`
- `docs/APPLICATION-COMPAGNON-VOICE-MATCH.md` est la spécification d'origine de l'application, développée
  depuis dans `rpi-android-voice-setup`.
