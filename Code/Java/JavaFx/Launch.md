# Launch
Imports requis:
``` Java
import javafx.application.Application;
import javafx.stage.Stage;
```
***

Avant de faire une quelconque interface, on a besoin de dire à notre 
programme ce que nous allons faire.
Comme tout code en Java, on commence dans un `main`.
Cette méthode doit faire partie d'une classe enfant de `Application`,
on y utilise la méthode `launch` qui va lancer le GUI.

```Java
public class TestApplication extends Application {
    static void main(String[] args) {
        launch(args);
    }
}
```

Ce qui appelle une méthode `start`, qui doit être déclaré dans la même 
classe, en admettant en argument un `Stage`, soit une fenêtre.  

``` Java
public void start(Stage)
{
    // [...]
}
```

Suite de la documentation → [Stage](Stage.md)