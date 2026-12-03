---
Auteur: Frédéric Bourdet
Variables:
    testVmOldInterfaceName:
        name: testVmOldInterfaceName
        defaut: ens160
        aide: Nom de l'interface réseau de la VM Test-01 lorsqu'elle est encore hébergée par ESXi-01
        lib: Libellé
---

# Proxmox VE pour administrateurs VMware vSphere, réussir la transition

![proxmox_logo](ressources/proxmox_logo.png)

Suivez les instructions fournies par votre formateur pour vous connecter à votre environnement. Vous allez ouvrir une session sur une VM Windows Server 2019, qui sera votre poste de travail pour toute la durée de la formation  

* Sauf indication contraire, le mot de passe à utiliser sera toujours **Proxmox1!**
* Pour vous faire gagner du temps pendant les ateliers, un certain nombre de « facilités » ont été mises en place  

    * AutoLogon sur les VMs Windows  
    * Dans Firefox, favoris préconfigurés vers les outils d’administration  
    * Mots de passe pré-enregistrés dans Firefox

* Ces ateliers, ainsi que les captures d'écran qu'ils contiennent, ont été conçus avec Proxmox VE 9.3.1. Par choix pédagogique, l'environnement de formation n'est pas figé afin de vous permettre de travailler sur la dernière version disponible de Proxmox VE 9. Il est donc possible que certains écrans ou comportements diffèrent légèrement de ceux décrits dans ce document.

{{ sommaire() }}