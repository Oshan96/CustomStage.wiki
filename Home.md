# CustomStage

![CustomStage Logo][imgLogo]

---
## Table of contents
---
## 1) [Introduction to CustomStage](#introduction) 
+ What is CustomStage?
+ For whom?
+ Benifits of using CustomStage

## 2) [Installing](#installing)

## 3) [Examples](examples)
+ [Basic usage](#basic-usage)
+ Transparent Stage
+ Importing stylesheet to decorate the CustomStage
+ Using custom icons for close,minimize and maximize/restore
+ Using Navigation panes
    + Static navigation panes
    + Dynamic navigation drawers
        + CustomDrawer
        + Using built-in dynamic navigation drawers

## 4) Sample images

---
## Introduction 
---
> Everytime a JavaFx application is developed with `stage.initStyle(StageStyle.UNDECORATED)` resulting an Undecorated stage, there is a common issue that every developer has to be consirned with, which is creating a proper window which would be resposive, resizable, with native close,minimize, maximize/restore action button behaviour.

### What is CustomStage ? 

> CustomStage is a JavaFx Undecorated Stage which includes the native behaviour of the default JavaFx Decorated Stage and is fully stylable. So CustomStage reduces the time costedin developing the undecorated window but the actual application.

### For whom?

> Are you a developer who needs to focus less time developing your window, and want to focus more time on your application itself? 

>You need an already-built Undecorated window with all the native functionalities but also need to customize it the way you need? 

>## Then CustomStage is built for you.

### Benifits of using CustomStage

1) Native behaviour of a window 
    + Resizability
    + Window draggability
    + Responsiveness
    + Close,minimize,maximize/restore button behaviour
    + Title bar
    + Icon on task bar 

2) Stylable **_the way you want it to be_**
    + Style using methods
    + Load a stylesheet

3) Window aero snaps

4) Built-in navigation panes (Static navigation and Drawers)
    + Place navigation panes on Top/left/right/bottom side of the window
    + Built-in open/hide functionalities for Drawers (automatically detects whether the hide/open operation needs to be called)

5) Change the default icons for close,minimize,maximize/restore buttons

6) Change close,minimize,maximize/restore buttons' hover color

And many more ...
<br>
<br>

---
## Installing
---

> [Download](https://github.com/Oshan96/CustomStage/releases/download/v1.2.1/CustomStage-v1.2.1.jar) and add the jar file as a dependancy to your project<br><br>

---
## Examples
---

> Here are some examples for using CustomStage

**Important :** [CustomStageBuilder][file1] class object is used to construct objects of CustomStage.

---
### Basic Usage

```java
CustomStageBuilder builder = new CustomStageBuilder();
builder = builder.setWindowTitle("CustomStage example");
builder = builder.setTitleColor("white");
builder=builder.setWindowColor("blue"); //color can be name, hex or rgb value
CustomStage stage = builder.build();

stage.show();
```

> Or from method chaining ..

```java
CustomStage stage = new CustomStageBuilder()
                .setWindowTitle("CustomStage example")  //Sets the title
                .setTitleColor("rgb(255,255,255)")      //Color of title text
                .setWindowColor("#5675FA")              //Color of the window
                .build();

stage.show();
    
```

> Complete Source code : 

```java
import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.stage.Stage;
import lk.vivoxalabs.customstage.CustomStage;
import lk.vivoxalabs.customstage.CustomStageBuilder;

public class StageTest extends Application{

    public static void main(String args[]){
        launch(args);
    }

    @Override
    public void start(Stage primaryStage) throws Exception {

        CustomStage stage = new CustomStageBuilder()
                .setWindowTitle("CustomStage example")
                .setTitleColor("#FFFFFF")
                .setWindowColor("rgb(34,54,122)") 
                .build();

        stage.show();
    }
}
```

![Result][img1]    







[file1]: https://github.com/Oshan96/CustomStage/blob/master/src/lk/vivoxalabs/customstage/CustomStageBuilder.java

[imgLogo]: https://i.imgur.com/uV4rDEM.png
[img2]: https://thumb.ibb.co/dzdKBc/ex1.gif
[img1]: https://i.imgur.com/EHIIUGm.gif