# Corail-DarkGreen
Corail-DarkGreen est un suite d'utilitaires écrit en Node.js. Dans le même ordre d'idée que le projet <a href="https://github.com/gladir/corail">Corail</a> contenant une suite d'utilitaire le projet Corail-DarkGreen ce veut uniquement des utilitaires proposés pour le langage de programmation. De plus, il s'agit de script ayant pour but d'être exécuter en ligne de commande et non pas pour une page Web. Chaque commande est contenue dans un seul fichier, sans aucune dépendance.

<h2>Liste des fichiers</h2>

Voici la liste des différents fichiers proposés dans Corail-DarkGreen :

<table>
		<tr>
			<th>Nom</th>
			<th>Description</th>
		</tr>
		<tr>
			<td><b>gwbasic.js</b></td>
			<td>Cette commande permet de lancer l'interpréteur GW-BASIC.</td>
		</tr>
</table>

<h2>Utilisation</h2>

Node.js 18.15 ou plus récent est recommandé.

Lancer l'interpréteur :

```bash
node gwbasic.js
```

Exécuter un programme (l'extension <code>.BAS</code> est facultative) :

```bash
node gwbasic.js PROGRAMME.BAS
```

La commande <code>SYSTEM</code> quitte l'interpréteur et <code>Ctrl+C</code> interrompt le programme en cours.

<h2>Particularités dans un terminal</h2>

<ul>
	<li>L'éditeur de ligne reconnaît les flèches, Début, Fin, Inser, Suppr, Échap, les touches de fonction F1 à F10 et les raccourcis Alt+lettre.</li>
	<li>Les modes graphiques (<code>SCREEN 1, 2, 7, 8, 9</code>) sont affichés avec des demi-blocs en couleurs 24 bits.</li>
	<li><code>SOUND</code>, <code>PLAY</code> et <code>BEEP</code> respectent les durées, mais seul <code>BEEP</code> produit un son.</li>
	<li>Sous Windows, la saisie se fait ligne par ligne : <code>INKEY$</code> attend donc la touche Entrée et l'éditeur décrit plus haut n'est pas disponible.</li>
</ul>
