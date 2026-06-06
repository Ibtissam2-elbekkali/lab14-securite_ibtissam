# Contournement de la détection de root Android avec Frida et Objection

## Informations générales

* **Réalisé par :** Ibtissam EL BEKKALI
* **Système hôte :** Windows
* **Environnement mobile :** Android Emulator
* **Version Android observée :** Android 9
* **Application analysée :** OWASP UnCrackable Level 1
* **Package Android :** `owasp.mstg.uncrackable1`
* **Version Frida observée :** `16.5.9`
* **Version Objection observée :** `1.12.5`
* **Type d’analyse :** instrumentation dynamique
* **Cadre :** laboratoire pédagogique autorisé

> Ce laboratoire a été réalisé exclusivement sur une application OWASP volontairement vulnérable et dans un émulateur contrôlé. Aucune application de production, aucune donnée réelle et aucun système non autorisé n’ont été utilisés.

---

## 1. Objectif du laboratoire

L’objectif de ce laboratoire était de comprendre le fonctionnement d’une détection de root Android et de neutraliser temporairement cette protection à l’aide de deux outils d’instrumentation dynamique :

* Frida ;
* Objection.

Le travail consistait à :

1. observer le comportement initial de l’application ;
2. constater le blocage lié à la détection de root ;
3. charger un script Frida dans l’application ;
4. forcer les méthodes de détection à retourner une valeur négative ;
5. vérifier que l’écran principal devenait accessible ;
6. installer et utiliser Objection ;
7. exécuter la commande `android root disable` ;
8. comparer les deux méthodes.

---

## 2. Périmètre et règles éthiques

La seule application utilisée dans ce laboratoire était :

```text
OWASP UnCrackable Level 1
```

avec le package :

```text
owasp.mstg.uncrackable1
```

Les limites suivantes ont été respectées :

* aucune application réelle analysée ;
* aucun compte personnel utilisé ;
* aucune donnée sensible manipulée ;
* aucun service distant testé ;
* aucune exploitation offensive ;
* aucune modification permanente de l’APK ;
* instrumentation limitée à la session du laboratoire.

---

## 3. Comportement initial de l’application

L’application a d’abord été lancée normalement, sans Frida et sans Objection.

Elle a détecté l’environnement comme étant rooté et a affiché le message suivant :

```text
Root detected!
This is unacceptable. The app is now going to exit.
```

![Détection initiale du root](01_root_detected_avant.png)

Cette boîte de dialogue empêchait l’utilisation normale de l’application.

### État avant bypass

| Vérification               | Résultat |
| -------------------------- | -------- |
| Application lancée         | Oui      |
| Détection du root          | Active   |
| Message de blocage         | Présent  |
| Écran principal accessible | Non      |
| Champ de saisie utilisable | Non      |

---

## 4. Bypass avec Frida

### 4.1 Principe

Frida permet d’intercepter les méthodes Java pendant l’exécution d’une application Android.

Dans ce laboratoire, un script personnalisé a été utilisé afin de modifier le résultat des méthodes responsables de la détection de root.

Au lieu de retourner une valeur indiquant que l’appareil est rooté, les méthodes interceptées ont été forcées à retourner :

```text
false
```

La modification était temporaire et limitée à la session Frida.

L’APK installée n’a pas été modifiée définitivement.

### 4.2 Script utilisé

Le script utilisé était :

```text
uncrackable1_bypass.js
```

La commande exécutée était :

```powershell
frida -U -f owasp.mstg.uncrackable1 -l uncrackable1_bypass.js
```

Signification des options :

| Option                    | Description                                         |
| ------------------------- | --------------------------------------------------- |
| `-U`                      | Utiliser l’émulateur ou l’appareil Android connecté |
| `-f`                      | Démarrer l’application ciblée                       |
| `-l`                      | Charger un script JavaScript                        |
| `owasp.mstg.uncrackable1` | Package Android ciblé                               |
| `uncrackable1_bypass.js`  | Script contenant les hooks                          |

![Chargement du bypass root avec Frida](02_frida_bypass.png)

La console montre notamment :

```text
Script Frida chargé
Hook password installé
Bypass UnCrackable1 COMPLET installé
RootDetection.a() -> false
```

### Interprétation

La ligne :

```text
RootDetection.a() -> false
```

indique qu’une méthode de détection du root a été interceptée et forcée à répondre négativement.

L’application interprète donc l’environnement comme non rooté pour cette vérification.

---

## 5. Validation du bypass Frida

Après le chargement du script Frida, l’écran principal de l’application est devenu accessible.

![Application accessible après le bypass](03_application_apres_bypass.png)

Les éléments suivants étaient visibles :

* le titre `Uncrackable1` ;
* le champ `Enter the Secret String` ;
* le bouton `VERIFY` ;
* aucun message `Root detected!`.

### État après bypass

| Vérification                     | Résultat |
| -------------------------------- | -------- |
| Script Frida chargé              | Oui      |
| Hooks installés                  | Oui      |
| Méthode de root forcée à `false` | Oui      |
| Message de blocage               | Absent   |
| Écran principal accessible       | Oui      |
| Modification permanente de l’APK | Non      |

---

## 6. Comparaison avant et après Frida

| Élément                  | Avant Frida                | Après Frida                    |
| ------------------------ | -------------------------- | ------------------------------ |
| Détection du root        | Active                     | Neutralisée pendant la session |
| Message `Root detected!` | Présent                    | Absent                         |
| Fermeture annoncée       | Oui                        | Non                            |
| Champ de saisie          | Bloqué                     | Accessible                     |
| Bouton `VERIFY`          | Non utilisable normalement | Accessible                     |
| Modification permanente  | Non                        | Non                            |

Cette comparaison constitue la preuve principale du bypass réalisé avec Frida.

---

## 7. Installation d’Objection

Objection a ensuite été installé depuis PowerShell.

La commande utilisée était :

```powershell
pip install objection
```

![Installation d’Objection](04_installation_objection.png)

La sortie du terminal indique :

```text
installed package objection 1.12.5
```

et confirme la disponibilité de :

```text
objection.exe
```

### Résultat de l’installation

| Vérification                  | Résultat        |
| ----------------------------- | --------------- |
| Objection installé            | Oui             |
| Version visible               | `1.12.5`        |
| Exécutable disponible         | `objection.exe` |
| Erreur d’installation visible | Non             |

---

## 8. Bypass avec Objection

Objection est une surcouche à Frida qui propose des commandes prêtes à l’emploi.

La commande utilisée pour se connecter à l’application était :

```powershell
objection -g owasp.mstg.uncrackable1 explore
```

La console a affiché des avertissements indiquant que cette syntaxe est devenue obsolète :

```text
The option 'gadget' is deprecated.
Please use '-n' or '--name' instead.
```

```text
The command 'explore' is deprecated.
Use 'objection start' instead.
```

Ces messages sont des avertissements de compatibilité. Ils n’ont pas empêché l’ouverture de la console.

Dans la console Objection, la commande suivante a été exécutée :

```text
android root disable
```

![Exécution du bypass root avec Objection](05_objection_root_disable.png)

La console a enregistré le job suivant :

```text
Registering job 11385. Name: root-detection-disable
```

Cela indique qu’Objection a installé ses hooks de neutralisation de la détection de root.

---

## 9. Résultat avec Objection

La commande :

```text
android root disable
```

cherche généralement à neutraliser plusieurs vérifications Java courantes :

* recherche de fichiers `su` ;
* vérification de chemins liés au root ;
* vérification de `Build.TAGS` ;
* exécution de commandes comme `su` ou `which su` ;
* méthodes de bibliothèques de détection de root compatibles.

Le résultat visuel obtenu était identique à celui observé après l’utilisation de Frida : l’écran principal de l’application était accessible sans message `Root detected!`.

La capture de l’application après bypass est donc utilisée comme preuve fonctionnelle commune :

![Résultat fonctionnel après instrumentation](03_application_apres_bypass.png)

---

## Conclusion

Ce laboratoire m’a permis de comparer deux méthodes de contournement temporaire d’une détection de root Android.

Avant l’instrumentation, l’application **OWASP UnCrackable Level 1** affichait :

```text
Root detected!
```

et empêchait son utilisation normale.

Avec Frida, un script personnalisé a intercepté une méthode de détection et l’a forcée à retourner :

```text
false
```

L’écran principal de l’application est ensuite devenu accessible.

Avec Objection, la commande :

```text
android root disable
```

a enregistré le job :

```text
root-detection-disable
```

Le résultat visuel obtenu était également l’absence du message de détection de root, même si la session Objection a ensuite signalé la terminaison du processus.

Le bypass Frida a donc été validé avec succès, tandis que le bypass Objection a été observé avec une stabilité limitée.

**Laboratoire réalisé par Ibtissam EL BEKKALI.**
