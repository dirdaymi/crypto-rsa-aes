<div align="center">

![Université Mundiapolis](rapport/logo.png)

# TP3 : Cryptographie RSA et chiffrement hybride RSA–AES

**Module :** Cryptographie de Base, année universitaire 2026-2027
**Filière :** 3A cycle ingénieur informatique, spécialité sécurité et gestion des risques

**Réalisé par :** Abdel-hamid Mahamat Louki
**Professeur :** Pr. AGRIMA

</div>

---

## Objectifs

- Générer une paire de clés RSA-2048.
- Chiffrer et déchiffrer un message avec RSA-OAEP.
- Observer la limite de taille du chiffrement RSA.
- Protéger un document avec AES et le secret AES avec RSA (chiffrement hybride).

## Environnement

- Système Linux, outil `openssl`.
- Dossier de travail : `~/TP_RSA` (dépôt Git, captures dans `captures/`).
- Les données de ce TP sont fictives.

---

## Partie I : Préparation

### 1. Vérifier OpenSSL

```bash
$ openssl version
```

![screen (1)](captures/screen%20(1).png)

**Résultat relevé :** `OpenSSL 3.x.x` [À COMPLÉTER : version affichée sur la capture].

**Interprétation :** la commande confirme qu'OpenSSL est installé et indique sa version. Cette version doit prendre en charge les commandes `genpkey`, `pkey` et `pkeyutl`, ainsi que les options OAEP et `-pbkdf2` utilisées dans la suite du TP.

### 2. Créer le dossier

```bash
$ mkdir TP_RSA
$ cd TP_RSA
$ pwd
```

![screen (2)](captures/screen%20(2).png)

**Résultat relevé :** le dossier `TP_RSA` est créé et `pwd` affiche `/home/louki/TP_RSA`.

**Interprétation :** `mkdir` crée un espace de travail dédié et `cd` s'y place. Tous les fichiers du TP (clés, messages, fichiers chiffrés) y sont regroupés.

---

## Partie II : RSA

### 3. Créer le message

```bash
$ echo "Bonjour tout le monde" > message.txt
$ cat message.txt
```

![screen (3)](captures/screen%20(3).png)

**Résultat relevé :** `Bonjour tout le monde` s'affiche. `message.txt` fait 22 octets (21 caractères + 1 retour à la ligne).

**Interprétation :** `echo` écrit le texte suivi d'un retour à la ligne et `>` le redirige vers le fichier. `cat` vérifie le contenu. Ce fichier est le texte clair à protéger.

### 4. Générer la clé privée RSA-2048

```bash
$ openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out cle_privee.pem
$ ls -l cle_privee.pem
```

![screen (4)](captures/screen%20(4).png)

**Résultat relevé :** aucune sortie de `genpkey` ; `ls -l` montre que `cle_privee.pem` a été créé.

**Interprétation :** `genpkey` génère une clé privée, `-algorithm RSA` choisit l'algorithme et `-pkeyopt rsa_keygen_bits:2048` fixe la taille du module à 2048 bits. Le fichier est au format PEM (base64). Il contient les paramètres secrets (p, q, d) et doit rester confidentiel, d'où son exclusion du dépôt via `.gitignore`.

### 5. Vérifier la clé privée

```bash
$ openssl pkey -in cle_privee.pem -check -noout
```

![screen (5)](captures/screen%20(5).png)

**Résultat relevé :** `Key is valid`.

**Interprétation :** `-check` vérifie la cohérence mathématique de la clé (relations entre p, q, n, e et d). `-noout` évite d'afficher la clé à l'écran. La clé est donc utilisable.

### 6. Extraire la clé publique

```bash
$ openssl pkey -in cle_privee.pem -pubout -out cle_publique.pem
$ openssl pkey -pubin -in cle_publique.pem -text -noout
```

![screen (6)](captures/screen%20(6).png)

**Résultat relevé :** `Public-Key: (2048 bit)`, le module (`Modulus`) et `Exponent: 65537 (0x10001)`.

**Interprétation :** `-pubout` extrait de la clé privée uniquement la partie publique (n, e), qui peut être partagée. L'exposant 65537 est la valeur standard : elle rend le chiffrement rapide tout en restant sûre. Le module de 2048 bits détermine la taille maximale des blocs RSA.

### 7. Chiffrer le message

```bash
$ openssl pkeyutl -encrypt -pubin -inkey cle_publique.pem -in message.txt -out message.enc \
  -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -pkeyopt rsa_mgf1_md:sha256
$ wc -c message.txt message.enc
```

![screen (7)](captures/screen%20(7).png)

**Résultat relevé :** `message.txt` = 22 octets, `message.enc` = 256 octets.

**Interprétation :** `pkeyutl -encrypt` chiffre avec la clé publique. Le padding OAEP (avec SHA-256 et MGF1-SHA256) ajoute de l'aléa : chiffrer deux fois le même message donne deux résultats différents, et il protège contre les attaques sur le RSA « brut ». Le chiffré fait toujours 256 octets, soit la taille du module (2048 bits ÷ 8), quelle que soit la taille du message.

### 8. Déchiffrer et comparer

```bash
$ openssl pkeyutl -decrypt -inkey cle_privee.pem -in message.enc -out message_dec.txt \
  -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -pkeyopt rsa_mgf1_md:sha256
$ cat message_dec.txt
$ cmp message.txt message_dec.txt
$ echo $?
```

![screen (8)](captures/screen%20(8).png)

**Résultat relevé :** `cat` affiche `Bonjour tout le monde`, `cmp` n'affiche rien et `echo $?` retourne `0`.

**Interprétation :** seule la clé privée permet de déchiffrer. `cmp` compare les deux fichiers octet par octet : il ne produit aucune sortie et renvoie le code `0` quand ils sont identiques (`1` s'ils diffèrent). Le message est donc restitué sans altération. Les options OAEP doivent être les mêmes qu'au chiffrement.

---

## Partie III : Limite RSA

### 9. Tester un fichier trop grand

```bash
$ head -c 500 /dev/zero > grand.txt
$ openssl pkeyutl -encrypt -pubin -inkey cle_publique.pem -in grand.txt -out grand.enc \
  -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -pkeyopt rsa_mgf1_md:sha256
```

![screen (9)](captures/screen%20(9).png)

**Résultat relevé :** `grand.txt` fait 500 octets ; le chiffrement échoue avec une erreur du type `data too large for key size`.

**Interprétation :** avec RSA-2048 et OAEP-SHA256, la taille maximale du clair est 256 − 2×32 − 2 = **190 octets**. Les 500 octets dépassent cette limite, donc l'opération est refusée. RSA ne peut pas chiffrer directement un fichier volumineux, ce qui justifie le chiffrement hybride.

---

## Partie IV : Chiffrement hybride

### 10. Créer le document et le secret

```bash
$ echo "Ceci est un document confidentiel." > document.txt
$ openssl rand -hex 32 > aes.key
$ wc -c aes.key
```

![screen (10)](captures/screen%20(10).png)

**Résultat relevé :** `document.txt` fait 35 octets ; `aes.key` fait 65 octets.

**Interprétation :** `openssl rand -hex 32` génère 32 octets aléatoires (256 bits) issus d'un générateur cryptographique, écrits en hexadécimal : 64 caractères + 1 retour à la ligne = 65 octets. Ce secret sert de base au chiffrement AES.

### 11. Chiffrer le document avec AES

```bash
$ openssl enc -aes-256-cbc -pbkdf2 -in document.txt -out document.enc -pass file:./aes.key
$ wc -c document.txt document.enc
```

![screen (11)](captures/screen%20(11).png)

**Résultat relevé :** `document.txt` = 35 octets, `document.enc` = 64 octets.

**Interprétation :** `enc -aes-256-cbc` chiffre avec AES, clé de 256 bits, en mode CBC. `-pbkdf2` dérive la clé et le vecteur d'initialisation à partir du contenu de `aes.key` (passé par `-pass file:`), avec un sel aléatoire. Le fichier chiffré commence par un en-tête de 16 octets (`Salted__` + sel de 8 octets). Le clair de 35 octets est complété par un padding jusqu'à 48 octets (multiple de 16), d'où 16 + 48 = 64 octets.

### 12. Protéger le secret AES avec RSA

```bash
$ openssl pkeyutl -encrypt -pubin -inkey cle_publique.pem -in aes.key -out aes.key.enc \
  -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -pkeyopt rsa_mgf1_md:sha256
$ wc -c aes.key aes.key.enc
```

![screen (12)](captures/screen%20(12).png)

**Résultat relevé :** `aes.key` = 65 octets, `aes.key.enc` = 256 octets.

**Interprétation :** le secret AES (65 octets) est inférieur à la limite de 190 octets, il peut donc être chiffré par RSA-OAEP. Seul le détenteur de la clé privée pourra le récupérer. C'est le principe du chiffrement hybride : AES protège le document, RSA protège le secret AES.

### 13. Récupérer le secret

```bash
$ openssl pkeyutl -decrypt -inkey cle_privee.pem -in aes.key.enc -out aes_dec.key \
  -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -pkeyopt rsa_mgf1_md:sha256
$ cmp aes.key aes_dec.key
$ echo $?
```

![screen (13)](captures/screen%20(13).png)

**Résultat relevé :** `cmp` n'affiche rien et `echo $?` retourne `0`.

**Interprétation :** le déchiffrement RSA avec la clé privée restitue exactement le secret AES d'origine. `aes_dec.key` est identique à `aes.key`, ce qui prouve que le secret a été transmis sans perte.

### 14. Déchiffrer et vérifier le document

```bash
$ openssl enc -d -aes-256-cbc -pbkdf2 -in document.enc -out document_dec.txt -pass file:./aes_dec.key
$ cat document_dec.txt
$ cmp document.txt document_dec.txt
$ echo $?
```

![screen (14)](captures/screen%20(14).png)

**Résultat relevé :** `cat` affiche `Ceci est un document confidentiel.`, `cmp` n'affiche rien et `echo $?` retourne `0`.

**Interprétation :** `-d` déchiffre. Il faut réutiliser les mêmes paramètres qu'au chiffrement (`-aes-256-cbc -pbkdf2`) avec le secret récupéré. Le document retrouvé est identique à l'original : la chaîne complète fonctionne (clé privée → secret AES → document).

### Vue d'ensemble des fichiers

```bash
$ ls -l
```

![screen (15)](captures/screen%20(15).png)

---

## Récapitulatif des tailles

| Fichier clair | Taille | Fichier chiffré | Taille | Méthode |
|---|---|---|---|---|
| `message.txt` | 22 octets | `message.enc` | 256 octets | RSA-OAEP |
| `grand.txt` | 500 octets | (échec) | n/a | RSA-OAEP, limite de 190 octets |
| `aes.key` | 65 octets | `aes.key.enc` | 256 octets | RSA-OAEP |
| `document.txt` | 35 octets | `document.enc` | 64 octets | AES-256-CBC |

---

## Questions de synthèse

**1. Quelle clé sert au chiffrement RSA ? Et au déchiffrement ?**
Le chiffrement utilise la **clé publique** du destinataire ; le déchiffrement utilise sa **clé privée**, qui ne doit jamais être transmise.

**2. Pourquoi un message RSA chiffré fait-il 256 octets ?**
Le chiffré est un entier modulo n, codé sur la taille du module : 2048 bits ÷ 8 = 256 octets, quelle que soit la taille du message (22 octets ici).

**3. Pourquoi RSA ne peut-il pas chiffrer directement un grand fichier ?**
Le clair doit tenir dans un bloc plus petit que le module. Avec OAEP-SHA256, le maximum est de 190 octets (256 − 2×32 − 2). De plus, RSA est lent, car il repose sur des exponentiations modulaires sur de grands nombres.

**4. Quels deux fichiers Alice transmet-elle à Bob ?**
Elle transmet `document.enc` (le document chiffré avec AES) et `aes.key.enc` (le secret AES chiffré avec la clé publique de Bob). Bob utilise sa clé privée pour récupérer le secret, puis déchiffre le document.

**5. Pourquoi AES est-il utilisé pour le document ?**
AES est un chiffrement symétrique rapide, sans limite pratique de taille, adapté aux fichiers volumineux. La taille chiffrée reste proche de celle du clair (padding et en-tête en plus).

**6. Le mode AES-CBC garantit-il à lui seul l'intégrité et l'authenticité ?**
Non. CBC assure seulement la confidentialité. Un fichier chiffré modifié peut être déchiffré sans que l'altération soit détectée de façon fiable, et le mode est exposé à des attaques comme le padding oracle. Il faut ajouter un MAC (par exemple HMAC) ou utiliser un chiffrement authentifié comme AES-GCM.

---

## Consignes de sécurité

- Ne jamais transmettre la clé privée ni le secret AES en clair.
- Les données de ce TP sont fictives ; `cle_privee.pem`, `aes.key` et `aes_dec.key` sont exclus du dépôt via `.gitignore`.
- AES-CBC est utilisé ici pour l'apprentissage ; en production, privilégier un chiffrement authentifié tel qu'AES-GCM.

## Conclusion

1. Ce TP a permis de générer une paire de clés RSA-2048 et de vérifier leur validité avec OpenSSL.
2. Le chiffrement RSA-OAEP fonctionne sur de petits messages, avec un chiffré de 256 octets et une limite de 190 octets pour le clair.
3. Cette limite empêche de chiffrer directement un document volumineux avec RSA.
4. Le chiffrement hybride résout le problème : AES-256 chiffre le document et RSA protège le secret AES.
5. Les comparaisons `cmp` ont confirmé que tout est restitué à l'identique, mais AES-CBC n'assure pas l'intégrité, d'où la préférence pour AES-GCM en production.

---

*Rapport remis à Pr. AGRIMA, Université Mundiapolis.*