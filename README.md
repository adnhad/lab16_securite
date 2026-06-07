# LAB 16 - Inspection HTTPS Android et desactivation du SSL Pinning

Ce lab documente la preparation d'un environnement Windows pour inspecter le trafic HTTPS d'une application Android avec Frida, Objection, Burp Suite ou mitmproxy. L'objectif est de comprendre comment rediriger le trafic d'une application mobile de test vers un proxy d'analyse, puis comment utiliser Objection pour tenter de neutraliser les controles de SSL pinning pendant une session de test autorisee.

> Ce travail doit etre realise uniquement dans un cadre legal: application de laboratoire, environnement personnel, CTF, audit autorise ou formation encadree.

## Objectifs du lab

- Installer et valider les outils necessaires: `pipx`, `objection`, `frida` et `adb`.
- Verifier que l'emulateur Android est accessible depuis la machine Windows.
- Identifier les applications Android installees via Frida.
- Selectionner une application cible du lab, ici les packages `com.pwnsec.*`.
- Preparer l'inspection HTTPS avec un proxy comme Burp Suite ou mitmproxy.
- Comprendre les points de blocage possibles lors de l'attachement Objection/Frida.

## Architecture de test

Le scenario repose sur quatre elements:

1. **Machine Windows**: poste de controle contenant Python, pipx, Objection, Frida, ADB, Burp Suite et/ou mitmproxy.
2. **Emulateur Android**: appareil de test expose via ADB.
3. **Application Android cible**: application du lab, par exemple `com.pwnsec.firestorm`.
4. **Proxy HTTPS**: Burp Suite ou mitmproxy, utilise pour intercepter et analyser les requetes.

Flux attendu:

```text
Application Android -> Proxy configure sur Android -> Burp/mitmproxy -> Internet/API cible
```

Quand l'application utilise du SSL pinning, elle peut refuser le certificat du proxy. Objection sert alors a injecter des hooks Frida pour contourner ce controle pendant l'execution.

## Prerequis

- Windows 10/11.
- Python installe.
- Android SDK Platform Tools disponibles dans le PATH, ou accessibles depuis leur repertoire.
- Emulateur Android demarre.
- Frida installe cote machine et compatible avec le composant Frida utilise cote Android.
- Burp Suite ou mitmproxy lance en ecoute sur une interface accessible par l'emulateur.
- Certificat CA du proxy installe dans l'emulateur si necessaire.

## Etapes realisees avec captures

### 1. Installation de pipx

![Installation de pipx](images/img.png)

Cette capture montre l'installation de `pipx` avec la commande:

```powershell
pip install --user pipx
```

`pipx` permet d'installer des outils Python en ligne de commande dans des environnements isoles. C'est une bonne pratique pour Objection, car l'outil et ses dependances restent separes des autres projets Python.

Point important visible dans la capture: Windows signale que certains scripts sont installes dans un dossier qui n'est pas encore dans le `PATH`. Sans correction du `PATH`, la commande `pipx` ou les executables installes via `pipx` peuvent ne pas etre accessibles depuis un nouveau terminal.

### 2. Ajout de pipx au PATH et installation d'Objection

![Configuration de pipx et installation d'Objection](images/img_1.png)

La commande suivante ajoute les chemins de `pipx` au `PATH` utilisateur:

```powershell
pipx ensurepath
```

Ensuite, Objection est installe:

```powershell
pipx install objection
```

La capture confirme que `objection.exe` est disponible apres installation. Elle montre aussi un avertissement lie au chemin du dossier utilisateur contenant un espace. Cet avertissement n'empeche pas forcement l'outil de fonctionner, mais il peut compliquer certains chemins. En cas de comportement instable, il faut verifier:

- que le terminal a ete redemarre apres `pipx ensurepath`;
- que le dossier `.local\bin` est bien present dans le `PATH`;
- que la commande `objection` est resolue depuis le bon emplacement.

### 3. Verification d'Objection

![Aide et version d'Objection](images/img_2.png)

Cette capture valide l'installation d'Objection avec:

```powershell
objection --help
objection version
```

La commande `objection --help` affiche les options principales: connexion USB, connexion reseau, selection par nom ou identifiant de package, mode spawn, mode debug et commandes disponibles. La version affichee est:

```text
objection: 1.12.4
```

Cette etape confirme que l'outil est bien accessible depuis le terminal et pret a interagir avec Frida.

### 4. Verification de Frida

![Verification de Frida](images/img_3.png)

Frida est verifie avec deux commandes:

```powershell
frida --version
python -c "import frida; print(frida.__version__)"
```

Les deux sorties indiquent la version `17.9.5`. C'est important, car Objection s'appuie sur Frida. Une incoherence entre la version du client Frida sur Windows et le serveur/injecteur cote Android peut provoquer des erreurs d'attachement.

Point de controle: si Frida echoue plus tard, verifier que les versions cote machine et cote Android sont compatibles.

### 5. Verification d'ADB et detection de l'emulateur

![ADB et emulateur Android](images/img_4.png)

La capture montre:

```powershell
adb version
adb devices
```

ADB est installe et l'emulateur `emulator-5554` est detecte avec l'etat `device`. Cela signifie que la machine Windows peut communiquer avec l'environnement Android.

Sans cette etape, Frida et Objection ne pourraient pas cibler l'appareil via USB/ADB. Si aucun appareil n'apparait, il faut verifier que:

- l'emulateur est demarre;
- ADB est dans le `PATH`;
- `adb kill-server` puis `adb start-server` resolvent le probleme;
- le mode debug USB est actif pour un appareil physique.

### 6. Enumeration des processus avec Frida

![Liste des processus Frida](images/img_5.png)

La commande:

```powershell
frida-ps -U
```

liste les processus accessibles sur l'appareil connecte. On voit plusieurs applications et services Android, par exemple `Chrome`, `Settings`, `Calendar`, ainsi que des processus systeme.

Cette verification prouve que Frida communique bien avec l'appareil Android. C'est une etape essentielle avant d'utiliser Objection, car Objection depend de la capacite de Frida a lister et attacher des processus.

### 7. Recherche des applications cibles et tentative de session Objection

![Recherche des packages pwnsec et tentative Objection](images/img_6.png)

La commande suivante filtre les applications contenant `pwnsec`:

```powershell
frida-ps -Uai | findstr pwnsec
```

Les applications detectees sont:

```text
com.pwnsec.firestorm
com.pwnsec.ezmobile
com.pwnsec.snake
```

La cible choisie dans la capture est `com.pwnsec.firestorm`, puis une session Objection est tentee:

```powershell
objection -n com.pwnsec.firestorm start
```

La capture montre ensuite une trace d'erreur pendant l'attachement. Cela indique que l'application a ete identifiee, mais qu'Objection n'a pas reussi a s'y attacher correctement.

Pistes de correction:

- verifier que l'application `Firestorm` est lancee au moment de l'attachement;
- essayer la selection par gadget/package:

```powershell
objection -g com.pwnsec.firestorm explore
```

- essayer le demarrage en mode spawn:

```powershell
objection -g com.pwnsec.firestorm explore --startup-command "android sslpinning disable"
```

- verifier la compatibilite des versions Frida entre Windows et Android;
- redemarrer l'emulateur et relancer `adb devices`, puis `frida-ps -U`;
- si l'application est protegee ou se ferme trop vite, utiliser le mode spawn au lieu de l'attachement sur processus deja lance.

## Configuration du proxy HTTPS

Deux proxys peuvent etre utilises dans ce lab: Burp Suite ou mitmproxy.

### Option A - Burp Suite

1. Lancer Burp Suite.
2. Aller dans `Proxy > Proxy settings`.
3. Verifier que le listener ecoute sur `127.0.0.1:8080` ou sur une interface accessible depuis l'emulateur.
4. Configurer le proxy Android vers l'adresse de la machine hote.
5. Installer le certificat CA de Burp dans l'emulateur si l'application accepte les certificats utilisateur.

Sur un emulateur Android standard, l'adresse de la machine hote est souvent:

```text
10.0.2.2
```

Le proxy peut donc etre configure avec:

```text
Host: 10.0.2.2
Port: 8080
```

### Option B - mitmproxy

Lancer mitmproxy sur le port 8080:

```powershell
mitmproxy --listen-host 0.0.0.0 --listen-port 8080
```

Puis configurer l'emulateur Android avec:

```text
Host: 10.0.2.2
Port: 8080
```

Pour installer le certificat mitmproxy, ouvrir depuis le navigateur Android:

```text
http://mitm.it
```

## Desactivation du SSL pinning avec Objection

Une fois la session Objection ouverte sur l'application cible:

```powershell
objection -g com.pwnsec.firestorm explore
```

executer dans la console Objection:

```text
android sslpinning disable
```

Ensuite, relancer l'action reseau dans l'application Android. Si le contournement fonctionne, les requetes HTTPS deviennent visibles dans Burp Suite ou mitmproxy.

Commande utile pour lancer directement le hook au demarrage:

```powershell
objection -g com.pwnsec.firestorm explore --startup-command "android sslpinning disable"
```

## Checklist de validation

- `pipx` est installe et accessible.
- `objection version` retourne une version valide.
- `frida --version` fonctionne.
- `adb devices` montre l'emulateur en etat `device`.
- `frida-ps -U` liste les processus Android.
- `frida-ps -Uai | findstr pwnsec` identifie l'application cible.
- Burp Suite ou mitmproxy recoit le trafic HTTP/HTTPS.
- Objection s'attache a l'application cible.
- `android sslpinning disable` est execute dans la session Objection.
- Les requetes HTTPS de l'application apparaissent dans le proxy.

## Problemes frequents

### Objection n'est pas reconnu

Redemarrer le terminal apres:

```powershell
pipx ensurepath
```

Puis verifier:

```powershell
where objection
```

### ADB ne detecte pas l'appareil

Relancer le serveur ADB:

```powershell
adb kill-server
adb start-server
adb devices
```

### Frida liste les processus mais Objection echoue

Verifier que l'application cible est lancee, puis essayer:

```powershell
objection -g com.pwnsec.firestorm explore
```

ou:

```powershell
objection -g com.pwnsec.firestorm explore --startup-command "android sslpinning disable"
```

### Le trafic HTTPS n'apparait pas dans Burp/mitmproxy

Verifier:

- la configuration proxy de l'emulateur;
- l'adresse `10.0.2.2` pour joindre la machine hote;
- le port du listener proxy;
- l'installation du certificat CA;
- la presence d'un mecanisme de SSL pinning;
- l'execution effective du hook `android sslpinning disable`.

## Conclusion

Les captures montrent que l'environnement principal du lab est presque pret: `pipx`, Objection, Frida et ADB sont installes, l'emulateur est detecte, et les applications cibles `pwnsec` sont visibles. Le point restant a corriger est l'attachement Objection a `com.pwnsec.firestorm`, visible dans la derniere capture. Une fois cette etape resolue, la desactivation du SSL pinning peut etre appliquee et le trafic HTTPS peut etre inspecte dans Burp Suite ou mitmproxy.
