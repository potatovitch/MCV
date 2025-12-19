# MVC JavaFX sans FXML — Parties 4 à 7

Ce document contient **le code et les explications des parties 4 à 7** de l’exemple MVC JavaFX sans FXML :
- Modèle
- Vue
- Contrôleur
- Point d’entrée (Main)

---

## 4️⃣ Le MODÈLE

### `CompteurModel.java`

```java
package model;

public class CompteurModel {

    private int valeur = 0;

    public int getValeur() {
        return valeur;
    }

    public void incrementer() {
        valeur++;
    }

    public void decrementer() {
        valeur--;
    }
}
```

### Rôle du modèle
- Contient **les données** (`valeur`)
- Contient **la logique métier**
- Ne dépend **pas de JavaFX**
- Ne connaît ni la vue ni le contrôleur

---

## 5️⃣ La VUE (JavaFX sans FXML)

### `CompteurView.java`

```java
package view;

import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.layout.VBox;

public class CompteurView extends VBox {

    private Label label;
    private Button plus;
    private Button moins;

    public CompteurView() {
        label = new Label("0");
        plus = new Button("+");
        moins = new Button("-");

        this.setSpacing(10);
        this.getChildren().addAll(label, plus, moins);
    }

    public Label getLabel() {
        return label;
    }

    public Button getPlus() {
        return plus;
    }

    public Button getMoins() {
        return moins;
    }
}
```

### Rôle de la vue
- Gère **uniquement l’affichage**
- Crée les composants graphiques
- Fournit des getters pour le contrôleur
- Ne contient **aucune logique métier**

---

## 6️⃣ Le CONTRÔLEUR

### `CompteurController.java`

```java
package controller;

import model.CompteurModel;
import view.CompteurView;

public class CompteurController {

    private CompteurModel model;
    private CompteurView view;

    public CompteurController(CompteurModel model, CompteurView view) {
        this.model = model;
        this.view = view;

        view.getPlus().setOnAction(e -> {
            model.incrementer();
            updateView();
        });

        view.getMoins().setOnAction(e -> {
            model.decrementer();
            updateView();
        });
    }

    private void updateView() {
        view.getLabel().setText(
            String.valueOf(model.getValeur())
        );
    }
}
```

### Rôle du contrôleur
- Écoute les actions utilisateur
- Modifie le modèle
- Met à jour la vue
- Fait le lien entre modèle et vue

---

## 7️⃣ Point d’entrée de l’application

### `Main.java`

```java
import controller.CompteurController;
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.stage.Stage;
import model.CompteurModel;
import view.CompteurView;

public class Main extends Application {

    @Override
    public void start(Stage stage) {

        CompteurModel model = new CompteurModel();
        CompteurView view = new CompteurView();
        new CompteurController(model, view);

        Scene scene = new Scene(view, 200, 150);
        stage.setScene(scene);
        stage.setTitle("MVC JavaFX sans FXML");
        stage.show();
    }

    public static void main(String[] args) {
        launch();
    }
}
```

### Rôle de `Main`
- Point de départ de l’application JavaFX
- Instancie le modèle, la vue et le contrôleur
- Assemble les trois parties du MVC
