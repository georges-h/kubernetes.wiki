Welcome to the kubernetes wiki!

### Kubernetes
Que veut dire Kubernetes ? K8s ?
Le nom Kubernetes provient du grec, signifiant « aviateur» ou «pilote», et est la racine de «gouverneur» et «cybernétique». K8s est une abréviation dérivée en remplaçant les 8 lettres "ubernete" par 8.

### Qu'est-ce que Kubernetes ?
Kubernetes est une plate-forme open-source pour automatiser le déploiement, la mise à l'échelle et l'exploitation de conteneurs d'applications à travers des clusters d'hôtes, fournissant une infrastructure centrée sur les conteneurs.
Avec Kubernetes, vous êtes en mesure de répondre rapidement et efficacement à la demande des clients :
-	Déployez vos applications rapidement et de façon prévisible.
-	Échelonner vos applications à la volée.
-	Déployez en toute transparence de nouvelles fonctionnalités.
-	Optimisez l'utilisation de votre matériel en utilisant uniquement les ressources dont vous avez besoin.
L’objectif est de favoriser un écosystème de composants et d'outils qui soulagent la charge de l'exécution des applications dans les nuages publics et privés.
Kubernetes est :
-	Portable : public, privé, hybride, multi-cloud
-	Extensible : modulaire, debrochable, accrochable, composable
-	Auto-guérison : auto-placement, redémarrage automatique, autoréplication, auto-redimensionnement
Le projet Kubernetes a été lancé par Google en 2014. Kubernetes s'appuie sur une décennie et demie de l'expérience que Google a avec la production de charges à grande échelle, combinée avec les meilleures idées de la race et les pratiques de la communauté.

### Pourquoi utilisés les conteneurs ?

**L'ancienne méthode : plusieurs applications et une hôte**

![Older method](http://suwede.com/kubernetes/old.jpg)

Lourd, non portable, repose sur le gestionnaire de paquets du système d'exploitation


**La nouvelle méthode : déployer des conteneurs**

![New method](http://suwede.com/kubernetes/new.jpg)

Petit et rapide, utilise la virtualisation au niveau du système d'exploitation

L'ancienne méthode de déployer des applications était d'installer les applications sur un hôte à l'aide du gestionnaire de paquetages du système d'exploitation. Cela avait pour inconvénient d'enchevêtrer les exécutables, la configuration, les bibliothèques et les cycles de vie des applications entre eux et avec le système d'exploitation hôte. On pourrait construire des images de machines virtuelles immuables afin d'obtenir des déploiements et des déploiements prévisibles, mais les machines virtuelles sont lourdes et non portables.




La nouvelle méthode consiste à déployer des conteneurs basés sur la virtualisation au niveau du système d'exploitation plutôt que sur la virtualisation matérielle. Ces conteneurs sont isolés les uns des autres et à partir de l’hôte : ils ont leurs propres systèmes de fichiers, ils ne peuvent pas voir les processus des autre, et leur utilisation de ressources informatiques peuvent être limitées. Ils sont plus faciles à construire que les machines virtuelles, et parce qu'ils sont découplés de l'infrastructure sous-jacente et du système de fichiers hôte, ils sont transférables entre les nuages et les distributions de système d'exploitation.

Parce que les conteneurs sont petits et rapides, une application peut être emballée dans chaque conteneur. Cette relation un à un application-à-image représente tous les avantages des conteneurs. Avec des conteneurs, des images de conteneurs fixes peuvent être créées au moment de la génération/livraison, plutôt que du temps de déploiement, car chaque application n'a pas besoin d'être composée avec le reste de la pile d'applications ni d'environnement d'infrastructure de production. La génération d'images de conteneur au moment de la construction/livraison permet de transporter un environnement cohérent du développement, à la production. De même, les conteneurs sont beaucoup plus transparents que les machines virtuelles, ce qui facilite le suivi et la gestion. Cela est particulièrement vrai lorsque les cycles de vie des processus des conteneurs sont gérés par l'infrastructure plutôt que cachés par un superviseur de processus dans le conteneur. Enfin, avec une seule application par conteneur, la gestion des conteneurs revient à gérer le déploiement de l'application.

### Résumé des avantages des conteneurs :
-	**Création et déploiement agiles d'applications** : Augmentation de la facilité et de l'efficacité de la création d'images par conteneur par rapport à l'utilisation d'images de machines virtuelles.
-	**Développement, intégration et déploiement continus** : Fournit une compilation et un déploiement d'images de conteneurs fiables et fréquents grâce à des déploiements prévisibles rapides et simples (en raison de l'invariabilité de l'image).
-	**Séparation des préoccupations des développeurs et des opérateurs** : Créez des images de conteneur d'application au moment de la génération/livraison, plutôt que du temps de déploiement, ce qui découpe les applications de l'infrastructure.
-	**La cohérence environnementale à travers le développement, les tests et la production** : Fonctionne sur un ordinateur portable comme sur le cloud.
-	Portabilité de la distribution Cloud et le système d’exploitation : Fonctionne sur Ubuntu, RHEL, CoreOS, sur site, Google Container Engine et ailleurs.
-	**Gestion centrée sur l'application** : Augmente le niveau d'abstraction lors de l'exécution d'un système d'exploitation sur du matériel virtuel pour exécuter une application sur un système d'exploitation utilisant des ressources logiques.
-	**Micro-services libérés, élastiques, distribués librement** : Les applications sont fragmentées en petites pièces indépendantes et peuvent être déployées et gérées dynamiquement - et non pas une grosse pile monolithique fonctionnant sur une grande machine à usage unique.
-	**Isolation des ressources** : performances d'application prévisibles.
-	**Utilisation des ressources** : Haute efficacité et densité.

### Pourquoi ai-je besoin de Kubernetes et que peut-il faire ?
Au minimum, Kubernetes peut planifier et exécuter des conteneurs d'application sur des grappes de machines physiques ou virtuelles. Toutefois, Kubernetes permet également aux développeurs de «couper le cordon» aux machines physiques et virtuelles, passant d'une infrastructure centrée sur l'hôte à une infrastructure centrée sur les conteneurs, ce qui offre tous les avantages et bénéfices inhérents aux conteneurs. Kubernetes fournit l'infrastructure nécessaire pour construire un véritable environnement de développement axé sur les conteneurs.

Kubernetes satisfait un certain nombre de besoins communs aux applications en cours de production, telles que :
-	Co-localiser les processus auxiliaires, faciliter les applications composites et préserver le modèle à application unique par conteneur
-	Montage de systèmes de stockage
-	Distribuer des secrets
-	Contrôle de santé d'application
-	Réplication d'instances d'application
-	Auto-échelle horizontale
-	Nommage et découverte
-	L’équilibrage de charge
-	Mises à jour périodiques
-	La surveillance des ressources
-	L'accès au journal
-	Soutien à l'introspection et au débogage
-	Identité et autorisation
Cela fournit la simplicité de la plate-forme en tant que service (PaaS) avec la flexibilité de l'infrastructure en tant que service (IaaS) et facilite la portabilité entre les fournisseurs d'infrastructure.

### Pourquoi et comment Kubernetes est-il une plate-forme ?
Même si Kubernetes fournit beaucoup de fonctionnalités, il y a toujours de nouveaux scénarios qui pourraient bénéficier de nouvelles fonctionnalités. Les workflows spécifiques à l'application peuvent être rationalisés pour accélérer la vitesse du développeur. Une orchestration ad hoc acceptable initialement nécessite souvent une automatisation robuste à l'échelle. C'est pourquoi Kubernetes a également été conçu pour servir de plate-forme pour construire un écosystème de composants et d'outils pour faciliter le déploiement, l'échelle et la gestion des applications.

Les étiquettes permettent aux utilisateurs d'organiser leurs ressources à leur guise. Les annotations permettent aux utilisateurs de décorer les ressources avec des informations personnalisées pour faciliter leurs flux de travail et de fournir un moyen simple pour les outils de gestion à l'état de point de contrôle.
En outre, l'outil de contrôle Kubernetes est construit sur les mêmes API qui sont disponibles pour les développeurs et les utilisateurs. Les utilisateurs peuvent écrire leurs propres contrôleurs, planificateurs, etc., s'ils le souhaitent, avec leurs propres API pouvant être ciblées par un outil de ligne de commande universel.
Cette conception a permis à un certain nombre d'autres systèmes de construire au-dessus de Kubernetes.

### Kubernetes n’est pas :
Kubernetes n'est pas un système traditionnel PaaS (Platform as a Service). Il préserve le choix de l'utilisateur là où il est important.
-	Kubernetes ne limite pas les types d'applications pris en charge. Il ne dicte pas les Framework d'application (par exemple, Wildfly), restreint l'ensemble des temps d'exécution de langage pris en charge (par exemple, Java, Python, Ruby), ne s'adresse qu'aux applications à 12 facteurs et ne distingue pas les "applications" des "services". Kubernetes vise à supporter une variété de charges de travail extrêmement diverses, y compris des charges de travail stateless, stateful et de traitement des données. Si une application peut s'exécuter dans un conteneur, elle doit fonctionner correctement sur Kubernetes.
-	Kubernetes ne fournit pas de middleware (par exemple, des bus de message), des cadres de traitement de données (par exemple, Spark), des bases de données (par exemple, mysql) ni des systèmes de stockage en grappe (par exemple, Ceph) en tant que services intégrés. Ces applications fonctionnent sur Kubernetes.
-	Kubernetes ne dispose pas d'un marché de services de déploiement de clics.
-	Kubernetes n'est pas affiché dans l'espace source-image. Il ne déploie pas le code source et ne construit pas votre application. Le flux de travail d'intégration continue (IC) est un domaine dans lequel différents utilisateurs et projets ont leurs propres exigences et préférences. Il prend en charge le flux de travail IC sur Kubernetes, mais ne déterminons pas comment cela devrait fonctionner.
-	Kubernetes permet aux utilisateurs de choisir les systèmes de journalisation, de surveillance et d'alerte de leur choix. (Bien que fournir quelques intégrations comme preuve de concept.)
-	Kubernetes ne fournit ni ne mandate un langage / système de configuration d'application complet (par exemple, jSONnet).
-	Kubernetes ne fournit ni n'adopte de systèmes complets de configuration, de maintenance, de gestion ou d'auto-guérison de la machine.

D'autre part, un certain nombre de systèmes PaaS fonctionnent sur Kubernetes, tels que Openshift, Deis et Eldarion. Ont peut également lancer notre propre PaaS personnalisé, nous intégrer à un système IC de notre choix, ou ce débrouiller avec Kubernetes : apportez nos images de conteneur et déployez-les sur Kubernetes.
Étant donné que Kubernetes fonctionne au niveau de l'application plutôt que juste au niveau du matériel, il fournit certaines fonctionnalités généralement applicables aux offres PaaS, telles que le déploiement, la mise à l'échelle, l'équilibrage de charge, l'enregistrement, la surveillance, etc. Cependant, Kubernetes n'est pas monolithique. Les solutions par défaut sont facultatives et peuvent être connectées.
De plus, Kubernetes n'est pas un simple «système d'orchestration» ; Il élimine le besoin d'orchestration. La définition technique de «orchestration» est l'exécution d'un workflow défini : faire A, puis B, puis C. En revanche, Kubernetes est composé d'un ensemble de processus de contrôle indépendants et composables qui entraînent en continu l'état courant vers l'état souhaité. Il ne devrait pas être important comment allez de A à C : il faut le faire seulement. Le contrôle centralisé n'est pas non plus nécessaire ; L'approche s'apparente d'avantage à la «chorégraphie». Il en résulte un système plus facile à utiliser et plus puissant, robuste, résistant et extensible.

> Un petit exemple sur l'implementation de Kubernetes dans Ubuntu 16.04

### **Install VMBoxManage on Ubuntu VMWare**

`sudo apt-get install vmboxmanage`

`sudo wget http://download.virtualbox.org/virtualbox/5.0.20/Oracle_VM_VirtualBox_Extension_Pack-5.0.20-106931.vbox-extpack`


`sudo VBoxManage extpack install ./Oracle_VM_VirtualBox_Extension_Pack-5.0.20-106931.vbox-extpack`

### **Install minikubes**

`sudo curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.18.0/minikube-linux-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin`



### **Start minikubes**

`minikube start`

`kubectl run hello-minikube --image=gcr.io/google_containers/echoserver:1.4 --port=8080`

`kubectl expose deployment hello-minikube --type=NodePort`

`kubectl get pod`

`minikube dashboard`




[https://github.com/kubernetes/minikube](https://github.com/kubernetes/minikube)