## Pré-requis

+ Vous disposez de votre propre serveur, et vous pouvez vous y   connecter via un utilisateur ayant des droits sudo.

+ Vous pouvez vous connecter à ce serveur via SSH

+ Composer est installé sur votre serveur. Sinon suivre ces [instructions](https://getcomposer.org/doc/faqs/how-to-install-composer-programmatically.md)

## Préparation du serveur distant

Connectez-vous à votre serveur en ssh et créer un dossier où se situera votre projet

```bash
sudo mkdir -p /var/www/html/picturActiv
cd /var/www/html
sudo chown -R nom_utilisateur:nom_utilisateur picturActiv
```

Assurons nous d'avoir PHP installé sur notre machine distante et quelques modules importants. Pour ma part, il s'agit de PHP 7.2

```bash
sudo apt install php php-fpm php-cli php-xml php-common php-opcache php-gd php-curl php-mysql php-zip php-mbstring
```
## Préparation du serveur distant
```bash
curl -LO https://deployer.org/deployer.phar
sudo mv deployer.phar /usr/local/bin/dep
sudo chmod +x /usr/local/bin/dep
```
## Préparation du projet

il faut recuperer le projet d'un VCS

```bash
    git clone 'L url du projet'
```

### A rajouter dans le projet ou a faire lien : 
https://www.geekco.fr/posts/fr/deployer-automatiquement-votre-projet-symfony-grace-a-deployer-1-3

Partie Configuration du fichier deploy.php

## Déploiment

Nous voilà prêts à déployer notre projet.

```bash
dep deploy -vvv
```