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
# B) Vykreslování relativně vs. absolutně
### B: Zadání:
Želví grafiku můžeme chápat jako „relativníˇ vykreslování – udáváme vždy, jak změnit polohu  relativně  k  aktuálnímu  bodu.  „Absolutníˇ  vykreslování  znamená,  že  udáváme absolutní souřadnice bodů, které se mají spojit (viz příklad ve slidech). Vykreslete pentagram (obrázek A) oběma způsoby. U ostatních obrázků se zamyslete, který ze způsobů je pro vykreslení vhodnější, a ten použijte.
### B: A relativně: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv3/BARelative.svg
![](https://github.com/martinm1/IV122/blob/master/cv3/BARelative.png)
### B: A relativně: Kód:
```java
    public static void BARelative(double step){
        int size = 500;
        SVG svg = new SVG(size, size, "BARelative");
        
        Turtle turtle = new Turtle();
        turtle.initTurtle(size/2, size/2, 0, svg);
        turtle.pendown();
        
        for(int i = 0; i< 5; i++){ //pentagram
            turtle.forward(step);
            turtle.right(144* 2*Math.PI/360);
        }
        
        turtle.left(72* 2*Math.PI/360);
        turtle.right(36* 2*Math.PI/360);
        
        
        double side = step/(2*Math.cos(36* 2*Math.PI/360));
        
        for(int i = 0; i< 5; i++){ //polygon
            turtle.forward(side);
            turtle.right(72* 2*Math.PI/360);
        }
        
        svg.save();
    }
```
### B: A absolutně: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv3/BAAbsolutive.svg
![](https://github.com/martinm1/IV122/blob/master/cv3/BAAbsolutive.png)
### B: A absolutně: Kód:
```java
    public static void BAAbsolutive(double step){
        int size = 500;
        SVG svg = new SVG(size, size, "BAAbsolutive");
        
        double pos1X = size/2;
        double pos1Y = size/2;
        
        double angle = 0;
        
        for(int i = 0; i < 5; i++){ //pentagram
            double pos2X = pos1X + step*Math.cos(angle); //generating sequence of points
            double pos2Y = pos1Y + step*Math.sin(angle);
            
            svg.line(pos1X, pos1Y, pos2X, pos2Y, 0, 0, 0);
            
            pos1X = pos2X;
            pos1Y = pos2Y;
            
            angle += 144* 2*Math.PI/360;
        }
        
        angle -= 72* 2*Math.PI/360;
        angle += 36* 2*Math.PI/360;
        
        double side = step/(2*Math.cos(36* 2*Math.PI/360));
        
        for(int i = 0; i< 5; i++){ //polygon
            double pos2X = pos1X + side*Math.cos(angle); //generating sequence of points
            double pos2Y = pos1Y + side*Math.sin(angle);
            
            svg.line(pos1X, pos1Y, pos2X, pos2Y, 0, 0, 0);
            
            pos1X = pos2X;
            pos1Y = pos2Y;
            angle += 72* 2*Math.PI/360;
        }
        
        svg.save();
    }
```