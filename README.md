# Rapport de LAB3-Security  — Observation du trafic Android avec Burp Suite

## 1. Vue d’ensemble

Ce laboratoire avait pour objectif de mettre en place un proxy d’observation entre un Android Emulator et une cible autorisée afin de comprendre le fonctionnement de l’analyse du trafic réseau mobile.

Le lab a été réalisé avec :

* Burp Suite
* Android Emulator (Pixel 5 API 37)
* Navigateur Chrome Android
* Cible de test autorisée (`example.com` / `iana.org`)

---

# 2. Objectifs pédagogiques

À la fin du lab, les objectifs suivants ont été atteints :

* Vérifier que le trafic Android passe par Burp Suite
* Observer les requêtes HTTP et HTTPS
* Comprendre le rôle des headers HTTP
* Comprendre le fonctionnement de HTTPS
* Comprendre le rôle d’un certificat CA
* Réaliser une interception contrôlée
* Produire une documentation technique reproductible

---

# 3. Environnement utilisé

| Élément         | Valeur                                 |
| --------------- | -------------------------------------- |
| Outil proxy     | Burp Suite Community Edition v2026.4.3 |
| Émulateur       | Pixel 5 API 37                         |
| Navigateur      | Chrome Android                         |
| Adresse IP hôte | `100.89.162.170`                       |
| Port proxy      | `8080`                                 |
| OS hôte         | Windows                                |
| Communication   | HTTP / HTTPS                           |

---

# 4. Étapes réalisées

---

# Étape 1 — Préparation de Burp Suite

Burp Suite a été installé puis lancé avec :

* `Temporary project`
* `Use Burp defaults`

L’onglet :

* `Proxy`
* `Intercept`

a été vérifié.

L’interception a été désactivée au départ :

```text
Intercept is off
```
<img width="616" height="527" alt="Screenshot 2026-05-21 213015" src="https://github.com/user-attachments/assets/d265d5d9-678b-4b93-927f-d7d57bf5219f" />
<img width="1919" height="1000" alt="Screenshot 2026-05-21 213510" src="https://github.com/user-attachments/assets/06013de7-191b-4828-a4d6-86702e0b3b3c" />
<img width="1907" height="1018" alt="Screenshot 2026-05-21 213651" src="https://github.com/user-attachments/assets/45d7bc44-9c0f-4ac2-8709-9a5f6dfb7198" />



---

# Étape 2 — Vérification du Proxy Listener

Le Proxy Listener de Burp a été configuré sur :

```text
*:8080
```

Le mode :

```text
All interfaces
```

a été activé afin de permettre la communication avec l’émulateur Android.
<img width="1472" height="921" alt="Screenshot 2026-05-21 213818" src="https://github.com/user-attachments/assets/3e28c671-fe84-45a2-8f56-8a7ad010b9a2" />
<img width="1457" height="912" alt="Screenshot 2026-05-21 213924" src="https://github.com/user-attachments/assets/c525b06f-078e-4514-86fe-23c43a69eabf" />


---

# Étape 3 — Identification de l’adresse IP hôte

La commande suivante a été utilisée :

```powershell
ipconfig
```

L’adresse IPv4 utilisée pour le lab était :

```text
100.89.x.x
```

Cette adresse a servi comme :

```text
<IP_HOTE>
```

---

# Étape 4 — Configuration du proxy Android
<img width="602" height="753" alt="Screenshot 2026-05-21 215300" src="https://github.com/user-attachments/assets/94d85c6d-1b68-4230-a011-f2b950b4b000" />


Le proxy a été configuré dans l’Android Emulator avec :

| Paramètre  | Valeur           |
| ---------- | ---------------- |
| Proxy mode | Manual           |
| Hostname   | `100.89.x.x` |
| Port       | `8080`           |

Une configuration via ADB a également été utilisée :

```powershell
.\adb -s emulator-5556 shell settings put global http_proxy 100.89.x.x:8080
```

---

# Étape 5 — Validation de capture HTTP

Le navigateur Chrome Android a accédé à :

```text
http://example.com
```
<img width="693" height="805" alt="Screenshot 2026-05-21 221021" src="https://github.com/user-attachments/assets/2964d50b-d64c-49cd-a357-bb3f1843cbab" />

Dans Burp Suite → `HTTP history`, plusieurs requêtes HTTP ont été observées.


## Observations

Les informations suivantes étaient visibles :

* méthode HTTP
* URL
* statut HTTP
* taille des réponses
<img width="1919" height="442" alt="Screenshot 2026-05-21 221106" src="https://github.com/user-attachments/assets/d7c1cfdc-1790-4c42-a8ff-d55c0d3a17ad" />

---

# Étape 6 — Analyse d’une requête HTTP

Une requête HTTP a été sélectionnée puis analysée dans :

* `Request`
* `Raw`
<img width="1908" height="1012" alt="Screenshot 2026-05-21 221228" src="https://github.com/user-attachments/assets/467eaeaa-3da3-492b-8d9d-21e1f6ce347c" />


## Exemple observé

```http
GET / HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

## Analyse

### Méthode GET

Permet de demander une ressource au serveur.

### Host

Indique le serveur cible.

### User-Agent

Donne des informations sur :

* Android
* navigateur
* version Chrome

### Headers HTTP

Les headers contiennent des métadonnées réseau importantes.

---

# Étape 7 — Interception contrôlée

L’option :

```text
Intercept on
```
<img width="1914" height="1016" alt="Screenshot 2026-05-21 221546" src="https://github.com/user-attachments/assets/01ac4493-810a-4f93-a9f0-c3861a317bf4" />

a été activée.

Les requêtes du navigateur Android ont alors été bloquées dans Burp Suite avant d’être envoyées vers Internet.

Le bouton :

```text
Forward
```

a permis de laisser passer les requêtes.
 <img width="655" height="796" alt="Screenshot 2026-05-21 222213" src="https://github.com/user-attachments/assets/f4eb2d53-cadc-4372-b583-01437ddd84ee" />

## Observations

Cette étape a démontré :

* le fonctionnement actif du proxy
* la différence entre mode passif et actif


---

# Étape 8 — HTTPS et certificat CA

Lors d’un accès HTTPS sans certificat CA Burp, Chrome Android affichait :

```text
NET::ERR_CERT_AUTHORITY_INVALID
```
<img width="553" height="793" alt="Screenshot 2026-05-21 222435" src="https://github.com/user-attachments/assets/4473dde8-b05c-40fb-a406-831c54d7fd01" />

Cela démontrait que :

* HTTPS protège contre l’interception
* Android ne faisait pas confiance au certificat Burp

Le certificat CA Burp a ensuite été :

* exporté
<img width="724" height="626" alt="Screenshot 2026-05-21 222806" src="https://github.com/user-attachments/assets/71b8e2d5-6b9e-4706-ba7c-5ba473a80a8b" />
<img width="975" height="729" alt="Screenshot 2026-05-21 222852" src="https://github.com/user-attachments/assets/73f65ef4-3797-48d9-88d5-92d59a8889ec" />
<img width="586" height="502" alt="Screenshot 2026-05-21 222907" src="https://github.com/user-attachments/assets/a066558b-e714-4209-b5a4-3c755a054bcf" />
<img width="1032" height="852" alt="Screenshot 2026-05-21 222942" src="https://github.com/user-attachments/assets/b51746af-faf0-4be3-ab16-d832389db406" />



* transféré dans l’émulateur
<img width="1067" height="104" alt="Screenshot 2026-05-21 223052" src="https://github.com/user-attachments/assets/de805f34-eb8e-469f-8ddb-3fd3e089ebb1" />

* installé comme :

```text
CA certificate
```
<img width="389" height="676" alt="Screenshot 2026-05-21 223320" src="https://github.com/user-attachments/assets/ee63ccae-66ee-4ed0-8485-6adfdea32960" /><img width="542" height="712" alt="Screenshot 2026-05-21 223344" src="https://github.com/user-attachments/assets/85692a35-8e75-4f17-916d-e87b9a632cba" /><img width="678" height="788" alt="Screenshot 2026-05-21 223545" src="https://github.com/user-attachments/assets/494e5b2b-8d2a-4e59-832a-60ef2ea364dd" />



Après installation :

* les requêtes HTTPS étaient visibles dans Burp
<img width="1919" height="999" alt="Screenshot 2026-05-21 223813" src="https://github.com/user-attachments/assets/b92f829f-d71d-486e-aca5-f96beaf63b26" />

* Chrome ne bloquait plus la connexion
  <img width="432" height="700" alt="Screenshot 2026-05-21 223933" src="https://github.com/user-attachments/assets/8356e7ca-b6c6-428b-8c00-0fd76c271619" />


## Observations

Burp pouvait désormais :

* lire le trafic HTTPS
* afficher les headers HTTPS
* intercepter les requêtes sécurisées

---

# Étape 9 — Nettoyage final

Le nettoyage du lab a été réalisé :

## Actions effectuées

### Désactivation du proxy Android

```powershell
.\adb -s emulator-5556 shell settings put global http_proxy :0
```
<img width="1094" height="85" alt="Screenshot 2026-05-21 224132" src="https://github.com/user-attachments/assets/226c3357-016b-43cb-9b34-8d9c2c9a22ff" />


### Suppression du certificat Burp

Le certificat :

```text
PortSwigger CA
```

a été supprimé depuis :

* User credentials
<img width="511" height="626" alt="Screenshot 2026-05-21 224253" src="https://github.com/user-attachments/assets/ee2e2bd2-4825-4d45-8c0a-5015582abaa0" />
<img width="648" height="557" alt="Screenshot 2026-05-21 224322" src="https://github.com/user-attachments/assets/a1f8fe81-cba8-4cd7-83fb-23ad296c9d36" />



### Vérification finale

Le site HTTPS fonctionnait normalement après suppression du certificat et du proxy.
<img width="575" height="718" alt="Screenshot 2026-05-21 224457" src="https://github.com/user-attachments/assets/1e4d1155-7f13-43a7-94d2-8a8ccc80979a" />


---

# 5. Analyse de sécurité

## Données observables

Le proxy permettait d’observer :

* URLs
* headers HTTP
* User-Agent
* paramètres
* cookies
* trafic HTTPS après installation du certificat

## Risques potentiels

* exposition des tokens dans les URLs
* fuite d’informations via headers
* interception possible si un certificat CA malveillant est installé

## Importance de HTTPS

HTTPS protège normalement contre :

* interception
* modification du trafic
* écoute réseau non autorisée

---

# 6. Recommandations défensives

* Utiliser HTTPS systématiquement
* Minimiser les données sensibles dans les URLs
* Sécuriser les cookies côté serveur
* Ne jamais installer de certificat CA inconnu sur un appareil personnel
* Supprimer les certificats de test après un lab
* Désactiver les proxys de test après utilisation

---

# 7. Conclusion

Ce laboratoire a permis de comprendre :

* le rôle d’un proxy d’interception
* le fonctionnement du trafic HTTP/HTTPS
* le rôle des certificats CA
* l’analyse du trafic réseau Android

Le lab a également montré l’importance :

* du chiffrement HTTPS
* du modèle de confiance des certificats
* des bonnes pratiques d’hygiène en environnement de test.


# Auteur :
ASSEKNOUR Sana
ENSA Marrakech - Cybersecurity
