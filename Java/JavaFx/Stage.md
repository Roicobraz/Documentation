# Stage
Imports requis:
``` Java
import javafx.stage.Stage;
```
***

Le `Stage` est la fenêtre en tant que tel.
On va pouvoir définir la base du GUI ici, comme la taille de la fenêtre, 
si elle est en plein écran ou non, etc.  

On y retrouve les méthodes suivantes : 

| Méthode                  | Fonction                                                | Valeur par défaut |
|--------------------------|---------------------------------------------------------|-------------------|
| `setTitle(String)`       | Nom de l'application en haut de la fenêtre              | empty String      |
| `setFullScreen(Boolean)` | Mets en plein écran (échap pour quitter le plein écran) | false             |
| `setResizable(Boolean)`  |                                                         | true              |
| `setIconified(Boolean)`  |                                                         | false             |
| `setMaximized(Boolean)`  |                                                         | false             |
| `setScene(Scene)`        | Initialiser une scene                                   |                   |
| `show()`                 | Afficher                                                |                   |

``` Java
public void start(Stage)
{
    stage.setTitle("Welcome to JavaFX!"); 
    stage.sizeToScene(); 
    stage.show(); 
}
```
