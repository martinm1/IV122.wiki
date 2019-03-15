# A) Knihovna pro želví grafiku
### A: Část 1: Zadání:
Vytvořte vlastní „knihovnuˇ pro práci s želví grafikou, tj. pro podporu minimálně následujících příkazů: forward(step), back(step), right(angle), left(angle), penup(), pendown(). Knihovna umožní také uložit výsledný obrázek do souboru (doporučeno použít SVG). Je doporučeno použít objektovou implementaci (třída Turtle).
### A: Část 1: Kód:
```java
package com.mycompany.cv3;

public class Turtle {
    double positionX;
    double positionY;
    double angle;
    boolean pen = false;
    SVG svg;
    
    
    public void initTurtle(double positionX, double positionY, double angle, SVG svg){
        this.positionX = positionX;
        this.positionY = positionY;
        this.angle = angle;
        this.svg = svg;
    }
    
    public void forward(double step){
        if(pen){
            svg.line(positionX, positionY, positionX + step*Math.cos(angle), positionY + step*Math.sin(angle), 0, 0, 0);
        }
        positionX += step*Math.cos(angle);
        positionY += step*Math.sin(angle);
    }
    
    public void back(double step){
        forward(-step);
    }
    
    public void right(double angle){
        this.angle += angle;
    }
    
    public void left(double angle){
        right(-angle);
    }
    
    public void penup(){
        pen = false;
    }
    
    public void pendown(){
        pen = true;
    }

    public double getPositionX() {
        return positionX;
    }

    public double getPositionY() {
        return positionY;
    }
}
```
### A: Část 2: Zadání:
Pro otestování knihovny vytvořte funkce pro vykreslení pravidelného mnohoúhelníku a různých hvězdiček.
### A: Část 2: Obrázky:
https://github.com/martinm1/IV122/blob/master/cv3/A1.svg \
https://github.com/martinm1/IV122/blob/master/cv3/A2.svg \
![](https://github.com/martinm1/IV122/blob/master/cv3/A1.png)
![](https://github.com/martinm1/IV122/blob/master/cv3/A2.png)
### A: Část 2: Kód:
```java
    public static void A1(double step){
        int size = 500;
        SVG svg = new SVG(size, size, "A1");
        
        Turtle turtle = new Turtle();
        turtle.initTurtle(size/2, size/2, 0, svg);
        turtle.pendown();
        
        for(int i = 0; i< 8; i++){
            turtle.forward(step);
            turtle.left(45* 2*Math.PI/360);
        }
        svg.save();
    }
    
    public static void A2(double step){
        int size = 500;
        SVG svg = new SVG(size, size, "A2");
        
        Turtle turtle = new Turtle();
        turtle.initTurtle(size/2, size/2, 0, svg);
        turtle.pendown();
        
        for(int i = 0; i< 9; i++){
            turtle.forward(step);
            turtle.left(160* 2*Math.PI/360);
        }
        svg.save();
    }
```