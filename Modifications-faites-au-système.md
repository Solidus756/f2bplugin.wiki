## Modifications faites au système 

* Le script va chercher et installer au besoin sudo et nagios-nrpe-plugin.
* Autoriser le serveur Nagios à communiquer avec la machine via NRPE.
* Ajouter l'utilisateur nagios au fichier `/etc/sudoers`, uniquement pour l'exécution du script.
* Générer le fichier de configuration du plugin en fonction des jails actives.
* Ajouter la commande au fichier `/etc/nagios/nrpe.cfg`.
* Afficher en fin d'installation les informations nécessaires à l'ajout du plugin dans Nagios ou Eyes Of Network