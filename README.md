# Aurora — mises à jour

> **Aurora 2.9.2 (1er janvier 2027)** : **une petite version, pour une Aurora plus solide**. Des mises à jour plus sûres, l'Equalizer qui
> répond tout de suite, et la vitesse de tes ventilateurs prête pour Aurora Display. Aurora est aussi mieux protégée : je te conseille
> cette version. Si tu as la 2.8.0 ou la 2.9.0, un clic sur « Installer » suffit.
>
> Depuis la 2.9.0 : le son de ton PC, sans quitter Aurora. Depuis la 2.8.0 : les mises à jour d'un seul clic. Depuis la 2.7.0 : la vitesse de ta mémoire et les fréquences de tes écrans, et une faille de sécurité corrigée. Depuis la 2.6.0 : Aurora voit ton téléphone, et qui va sur Internet. Depuis la 2.5.0 : Aurora voit Aurora Backup. Depuis la 2.4.0 : un dossier entier, d'un PC à l'autre. Depuis la 2.3.0 : Aura sort d'Aurora. Depuis la 2.2.0 : Aurora s'adapte à toi. Depuis la 2.1.0 : Aurora répond à tes questions. Depuis la 2.0.0 : l'essai de stabilité, le temps d'image et Aura. Depuis la 1.0.14 : la batterie de ton casque. Depuis la 1.0.13 : la grande revue. Depuis la 1.0.12 : des
> ventilateurs qui ne disparaissent plus. Depuis la 1.0.11 : les fichiers en double, en toute sécurité.
> Le site : **https://auroraapp.ca**

Aurora est un moniteur matériel pour Windows : températures, charge du processeur et de la carte
graphique, ventilateurs, disques, réseau, FPS en jeu et lecteur multimédia, dans un tableau de bord —
et un bilan de santé qui dit ce qui cloche.

Ce dépôt sert seulement à **diffuser les versions**. Il contient :

- `version.json` : la dernière version publiée, ce qu'elle apporte et l'empreinte de son installeur, qu'Aurora consulte une fois par
  jour ;
- les **Releases** : l'installeur `Aurora-Setup-<version>.exe` de chaque version, avec sa notice ;
- la Release **Aurora sur le Stream Deck** : le module `Aurora.streamDeckPlugin`, à télécharger à part.

## Installer ou mettre à jour

Depuis la 2.8.0, Aurora se met à jour elle-même : un clic sur « Installer », dans son bandeau. Pour une première installation, ou
depuis une version d'avant :

1. Ouvre la [dernière version](https://github.com/Neurogis44/aurora-mises-a-jour/releases/latest)
   et télécharge `Aurora-Setup-<version>.exe` (`Aurora-Setup.exe`, à côté, est le même fichier sous un nom fixe :
   [ce lien](https://github.com/Neurogis44/aurora-mises-a-jour/releases/latest/download/Aurora-Setup.exe) donne
   toujours la dernière version).
2. L'installeur est **signé électroniquement** : Windows affiche « Éditeur vérifié : Denis Desbiens ».
   Une version toute neuve peut encore déclencher SmartScreen les premiers jours : clique
   **Informations complémentaires**, vérifie le nom de l'éditeur, puis **Exécuter quand même**. Au téléchargement,
   Edge peut aussi dire que le fichier « n'est pas fréquemment téléchargé » : la marche à suivre, avec les vraies
   fenêtres, est sur https://auroraapp.ca/#installer.
3. L'installation demande les droits administrateur (nécessaires pour lire les capteurs) et
   installe au besoin Microsoft .NET 10 et le pilote PawnIO.

Le fichier `Lisez-moi.txt` joint à chaque version (`Readme.txt` en anglais) explique tout en détail,
y compris comment vérifier l'empreinte du fichier téléchargé.

## Bon à savoir

- Aurora ne crée aucun compte et n'envoie aucune mesure : la vérification de version est sa seule
  connexion sortante automatique, et elle se coupe dans **Réglages → Démarrage et mises à jour**.
- Les PC d'une même maison qui se suivent dans l'onglet « Mes PC » se passent les nouvelles versions,
  sans passer par Internet, et chacun vérifie la signature de l'installeur avant de le lancer. Ils peuvent
  aussi s'envoyer des fichiers, de la même façon : chiffrés, sans passer par Internet.
- L'onglet Windows ne change que ce que tu coches, par les moyens officiels de Windows, et jamais ses protections
  (Defender, pare-feu, contrôle de compte, mises à jour) : chaque réglage se remet d'un clic, et la désinstallation
  remet tout.
- La recherche des fichiers en double lit tes fichiers sur ton PC seulement, quand tu la lances : leurs noms ne vont
  nulle part, et seulement ce que tu coches part à la corbeille.
- Projet personnel, offert tel quel et sans garantie. Pour m'écrire : dans Aurora, **Réglages → Support**, ou
  contact@auroraapp.ca

## Licence

Aurora est gratuite, sous sa propre licence : tu peux l'utiliser partout, à la maison comme au travail, et
partager son installeur tel quel, mais pas la vendre ni la modifier. Texte complet : [LICENSE](LICENSE), et
https://auroraapp.ca/licence.
