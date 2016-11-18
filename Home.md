# VAGRANT DOC


VAGRANT https://www.vagrantup.com/

Qu’est ce que Vagrant ? https://www.synbioz.com/blog/vagrant_et_la_virtualisation_pour_faciliter_le_developpement

VAGRAND

# 1) Install Vagrant & VirtualBox

VirtualBox  https://www.virtualbox.org/

Vagrant https://www.vagrantup.com/

Vagrant permet d'accélerer la mise en place d'environnements de dev. Il permet de configurer et d'utiliser des machines virtuelles en quelques lignes de commandes.


# 2) Boxes:

VAGRANT ScotchBox

https://box.scotch.io/ 1) Download and Install Vagrant 2) Download and Install VirtualBox 3) Git clone https://github.com/scotch-io/scotch-box.git 4) Cd Go to ->  my-projec scotch-box -> vagrant up 5) Success! You can now access your project by visiting http://192.168.33.10/ Mettre les fichiers dans le dossier public

OU

VAGRANT & PUPHPET

TuTO https://www.youtube.com/watch?v=Yb20B0kPrro https://puphpet.com/ 1) Go -> https://puphpet.com/ -> Cobfig VM 2) Download VM 3) dézipper , renommez et mettre dans le dossier 4) Cd Go -> le dossier de VM -> vagrant up 5) ouvrir 192.168.56.101 Mettre les fichiers dans le dossier html Reg ex dans puphpetFinich Pour reinicialiser le Puphpet utiliser gliser sur https://puphpet.com/ - config.yaml

Command-Line Interface

https://www.vagrantup.com/docs/cli/halt.html

http://severin-bruhat.com/tutoriels/vagrant-premiers-pas/

vagrant up - lancer vagrant

vagrant ssh - Pour tester si vagrant est bien lancée

vagrant halt - vagrant stop

vagrant suspend - vagrant Sauvegarder et Pour mettre la VM en veille prolongée

vagrant resume - Pour relancer la VM




***



# 3) MySQL Database Access - Utilisation d'adminer pour mysql  

Site : https://www.adminer.org/

Étape 1: Télécharger Adminer
Télécharger le seul et unique fichier PHP d’Adminer. https://www.adminer.org/


Étape 2: Déposer le fichier par FTP
À l’aide de Filezilla par exemple, envoyez le fichier fraîchement télécharger vers votre espace d’hébergement. Pour plus de commodité, j’aime renommer le fichier en adminer.php. C’est plus sympa et plus facile à taper que adminer-4.1.0.php.

Étape 3: C’est tout
Rendez-vous à l’adresse www.votresite.com/adminer.php. Vous devriez être accueilli par cet écran:






_____________________________________________________________________________________________________________


© PR ROO : Agence web à Paris et à Lyon - Création site Internet | Référencement | Webmarketing | Réseaux Sociaux

http://prroo.com/
