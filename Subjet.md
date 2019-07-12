                                   **INF3723-Systèmes d'exploitation**


But de ce devoir est de vous faire pratiquer la programmation de threads, comme discuté dans les sessions Travaux Dirigés. SVP dirigez les questions concernant les détails d’implémentation et soumission au chargé des TD, M. Muktar Bappa. Il est important que les programmes aient des sorties uniformes pour permettre de contrôler aisément leur fonctionnement. Malheureusement, les programmes non-conformes devront être considérés comme non-fonctionnels.

_**Exercice threads : cas baigneur**_

Un baigneur qui se rend périodiquement à la piscine doit tenir compte de la disponibilité des ressources et des activités des autres baigneurs et se synchroniser par rapport à eux. Il doit attendre dans une file pour un panier où mettre ses vêtements ; puis il doit patienter pour occuper une cabine (respectivement pour se déshabiller et se rhabiller) avant et après son bain, Il rendra le panier à la sortie de la piscine.
Plus en détail, nous avons :
* 6 baigneurs nommés de A à F qui continuent à arriver à la piscine
* 3 paniers
* 4 cabines 

À son arrivée à la piscine, un baigneur doit obtenir un panier qu’il gardera jusqu’à sa sortie de la piscine. Après avoir obtenu un panier, le baigneur doit obtenir une cabine pour se changer, il restera dans la cabine M unités de temps. Puis il en sort (la cabine pourra donc être affectée à un autre baigneur), il va se baigner pour N unités de temps, il prend une autre cabine, il y reste pour O unités de temps, il sort enfin de la piscine et rend son panier. Il reste tranquille pour P unités de temps et puis il retourne à la piscine. Ci-après, la visualisation graphique des résultats. Les unités de temps sont obtenues par un générateur de nombres aléatoires entre 0 et N-1 millisecondes (N est un entier, vous pouvez considérer 999). 
Ci-dessous la classe permettant de générer des nombres aléatoires compris entre 0 et N-1 :

public class Utile {
	public static int aleat (int N) {
		return (int) ((Math.random()*997) % N);
	}
	
	// le thread s’endort pendant n millisecondes
	public static void pause (int n) {
		try {
			Thread.sleep (n);
	}
		catch (InterruptedException e) {
			System.out.println (e);
	}
	}
	
	// attente d’un nombre aléatoire de ms entre 0 et n
	public static void attente (int n) {
	try {
		Thread.sleep (aleat(n));
	} 	catch (InterruptedException e) {
		System.out.println (e);
	}
	}

} //Utile


**Travail à faire :** 

Réaliser le programme java implémentant le cas du baigneur tout en mettant en œuvre la synchronisation. L’exécution du programme devra montrer que l’utilisation des ressources est comme décrite ci-dessus et évidemment elle ne devra pas bloquer.

Vous devez utiliser deux sémaphores pour initialiser le nombre de paniers et de cabines. Vous devez séparer la simulation de l’affichage. De ce fait, chaque thread baigneur doit écrire son numéro et son état dans un tube commun à tous les baigneurs. Le thread d’affichage se chargera de présenter les résultats. 
Ci-après, la visualisation graphique des résultats. 







Les threads Baigneur écrivent dans le tube leur numéro et leur état (le baigneur A est dans le deuxième état qui est l’état panier, le baigneur B dans l’état 1 qui est l’état arrive, etc.). Le processus DessinBaigneurs lit dans le tube les résultats de la simulation et affiche graphiquement l’état de chaque processus.

 
Transmission des résultats des threads par l’intermédiaire d’une file.



Documents à soumettre par Moodle

Les instructions ci-dessous ont été élaborées pour normaliser le format de soumission, en vue de faciliter la correction. 
Tous les documents devront être soumis dans un répertoire .zip portant vos noms de famille : Nom1Nom2.zip. (Il n’y a pas de noms de famille identiques dans la classe).
Ce répertoire contiendra :
1-	Un répertoire Devoir avec le code Java bien compréhensible et avec des bons commentaires style JavDoe. Ceci sera organisé dans un sous-répertoire .bin contenant les .class et un sous-répertoire .src contenant les .java
2-	Votre programme qui devra écrire non seulement sur l’écran, mais aussi dans un fichier D:/DevINF3723Nom1Nom2
3-	Un fichier .jar pour faciliter l’importation de votre code dans Eclipse
4-	Un document text contenant toutes les parties du programme en forme directement lisible. C’est ce document qui sera étudié pour évaluer la qualité de votre code.
5-	Un document text montrant la sortie que votre programme a affiché pour vous
6-	Un document MS-Word ou .pdf avec une bonne présentation de votre solution (structure, fonctionnement et sortie). Ceci est important, je tiens à la bonne rédaction et aux bonnes explications. Voir section ‘Documentation’ ci-dessous.

Détails pour éviter des problèmes :
1-	Éviter les caractères spéciaux ou accentués dans les noms de répertoires et fichiers car certains outils pourraient les refuser.
2-	Le Main devra être bien identifié dans le nom de classe, p.ex. : TrainMain.java et devra contenir le mot ‘MAIN’ en commentaire au début. Nous exécuterons ce code.
3-	Assurez-vous que le programme fonctionne sur l’environnement Eclipse, car nous n’aurons pas le temps d’essayer différentes manières de le faire fonctionner.
4-	Utilisez un programme zip standard pour éviter des ennuis dans l’unzip

NB : Le plagiat des codes sources ne sera pas toléré. Chaque code source doit être unique. Vous pouvez discuter votre programme avec les collègues mais vous devrez écrire votre propre code.

DOCUMENTATION. La documentation est une partie importante de votre programme. Les normes pour la documentation seront celles que vous avez appris dans vos cours de 1ère année. Prochainement j’afficherai un document contenant des précisions à ce sujet.
 Pour l’instant, vous pouvez commencer la programmation.

