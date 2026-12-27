# Projet instrumental

Par ce projet, nous allons concevoir un système permettant de se filmer seul, en parvenant à ajouter des effets visuels à la vidéo en cours de façon fluide et sans interruption.

Le système est constitué d'une Raspberry Pi 5, 8 Go de RAM, équipée d'une caméra Module 3 et d'une carte microSD de 32 Go.
Pour la programmation du système, il est nécessaire de se munir d'un PC portable avec lecteur de carte SD et d'un téléphone avec une connexion à Internet permettant un partage de connexion.

Le partage de connexion est ce qui assure une connexion en local entre le PC portable, duquel nous allons programmer notre système, et la Raspberry Pi5. Si la wifi locale n'accorde pas aux utilisateurs toutes les autorisations, comme la wifi accessible par grand public, alors le lien PC portable - Raspberry Pi ne sera pas possible. Le partage de connexion via notre téléphone est donc ce qu'il y a de plus simple pour lier les deux appareils.


Passons désormais au principe de fonctionnement de ce projet.
<img width="673" height="472" alt="image" src="https://github.com/user-attachments/assets/b07e86e4-c88e-4f94-b61f-8f1aa12bc6cc" />

Dans un premier temps, pour mener à bien ce projet on installe MediaMTX sur la Raspeberry, on peut le faire de 2 manières différentes. Premièrement on peut directement dans le terminal de commande l’installer en utilisant la commande wget suivi du lien https trouvé directement sur github. De notre coté on s’est plutôt dirigés vers la deuxième méthode qui consiste à aller directement sur le site de MediaMTX et télécharger la bonne version du logiciel (j’ai oublié c’est laquelle) .
Lien de site : https://mediamtx.org/docs/kickoff/install
MediaMTX va nous permettre de gérer nos flux vidéos pour le streaming.

Au niveau de la caméra, on la branche simplement par USB au Raspberry Pi puis, via une fenêtre sur le navigateur de notre PC portable, on écrit l’adresse suivante https://<adresseIP>: 8889(port relié à la caméra) associée à la bonne portion de code dans un éditeur de texte.

Code correspondant :
paths:
  cam:
    source: rpiCamera

Il suffit ensuite de faire exécuter ce code pour enclencher le flux de vidéo en continue. C’est ce premier flux qui va servir dans un deuxième temps à la partie traitement d’image, par analogie avec un système, on peut dire qu’il jouera le rôle d’entrée du système.
A noter qu’avec un code adapté on peut également prendre des photos ou des vidéos et les enregistrer.
 
Dans un deuxième temps, on va créer un environnement virtuel (ligne correspondante à écrire j’ai oublié)pour tout ce qui va être code relatif aux traitements d’images. Ensuite à l'aide de notre LLM préféré (Gemini) on génère des codes correspondant à nos attentes. On a généré plusieurs versions qu’on a amélioré puis on a sélectionné la meilleure selon nos critères(peut-etre ici expliquer plus en profondeur): peu de délai entre les changements à l’image ou signe activant le système par exemple. Le traitement d’image par IA nécessite l’installation sur la Raspberry Pi de plusieurs éléments open source que sont MediaPipe, OpenCV ou encore la bibliothèque numpy de Python. MediaPipe va servir à exécuter des modèles IA et d’utiliser le machine learning tandis qu’OpenCV et numpy sont deux bibliothèques. La première est libre de droit est va permettre de gérer le traitement d’image en temps réels alors que l’autre va être utilisé pour gérer les tableaux de valeurs dans notre code car celui-ci identifie les mouvements de la main à des coordonnées.

Après avoir généré le code on crée un nouveau flux vidéo qui prend en compte le traitement d’image effectué par ce code. Ce nouveau flux vidéo est ainsi modifiable et dépendant du code de traitement d’image(analogie avec la sortie du système).

Dans un troisième temps, on remarque que notre caméra est fixe pour pallier à cela on a tenté de rajouter 2 servomoteurs l’un pour la rotation vertical, l’autre pour la rotation vertical. Pour cela on refait appel à notre LLM préféré (Gemini) (et à la fiche technique du composant) qui nous génère un code permettant de lier le servomoteurs à notre Raspeberry Pi.	La caméra pourra ainsi se déplacer en fonction du mouvement de la main. Cependant après avoir généré un premier code on a essayé mais cela n’a pas fonctionné.

Par conséquent faire fonctionner les servomoteurs est une possibilité d’amélioration future pour notre projet. Également on pourrait ajouter d’autres mouvements ou encore ne pas se limiter aux mains(à compléter).

Pour finir, avec le même matériel on aurait pu (à compléter j’ai pas d’inspi)

Commentaire sur la vidéo : Notre acquisition commence lorsque le système détecte les deux mains ouverte. Lorsque la main gauche est ouverte la main droite peut effectuer les symboles reconnus par le système mais dès qu’elle est fermé l’acquisition s’arrête. Sur notre écran on peut observer les donnée d’acquisition du système.
							
On a de la gauche vers la droite l’état du système, l’état de la main servant à l’acquisition(gauche), le grossissement du zoom, la couleur actuelle du stream, la rotation de l’image, le nombre de main détecté (il en faut 2 pour que le système fonctionne), le geste détecté et son échelle de ressemblance avec le geste de reférence (de 0 à 1), celui -ci à un impacte s’il correspond au moins à 50% au geste de référence dans ce cas-là la police d’écriture devient verte. Comme piste d’amélioration on pourrait fixer une valeur seuil pour que le changement  s’effectue et ainsi mieux contrôler le système.


