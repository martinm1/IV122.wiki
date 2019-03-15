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
### B: B absolutně: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv3/BBAbsolutive.svg
![](https://github.com/martinm1/IV122/blob/master/cv3/BBAbsolutive.png)
### B: B absolutně: Kód:
```java
    public static void BBAbsolutive(int numberOfIterations){
        int size = 500;
        SVG svg = new SVG(size, size, "BBAbsolutive");
        
        double[] pointsX = new double[4];
        double[] pointsY = new double[4];
        
        pointsX[0] = 0;
        pointsY[0] = 0;
        
        pointsX[1] = size;
        pointsY[1] = 0;
        
        pointsX[2] = size;
        pointsY[2] = size;
        
        pointsX[3] = 0;
        pointsY[3] = size;
        
        for(int i = 0; i< numberOfIterations; i++){
            for(int j = 0; j < 4; j++){
                svg.line(pointsX[j], pointsY[j], pointsX[(j+1)%4], pointsY[(j+1)%4], 0, 0, 0);
            }
            
            double point0Xorig = pointsX[0];
            double point0Yorig = pointsY[0];
            
            
            for(int j = 0; j < 3; j++){
                double numberX = pointsX[j] + (1.0/4.0)*(pointsX[j+1] - pointsX[j]);
                pointsX[j] = numberX;
                
                double numberY = pointsY[j] + (1.0/4.0)*(pointsY[j+1] - pointsY[j]);
                pointsY[j] = numberY;
            }
            
            double numberX = pointsX[3] + (1.0/4.0)*(point0Xorig - pointsX[3]);
            pointsX[3] = numberX;
                
            double numberY = pointsY[3] + (1.0/4.0)*(point0Yorig - pointsY[3]);
            pointsY[3] = numberY;
        }
        
        svg.save();
    }
```
### B: C absolutně: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv3/BCAbsolutive.svg
![](https://github.com/martinm1/IV122/blob/master/cv3/BCAbsolutive.png)
### B: C absolutně: Kód:
```java
    public static void BCAbsolutive(double radius, double step){
        int size = 500;
        SVG svg = new SVG(size, size, "BCAbsolutive");
        
        double centerX = size/2;
        double centerY = size/2;
        
        for(double i = -radius; i < radius; i+=step){
            
            double angle = Math.acos(i/radius);
            
            svg.line(centerX + i, centerY + radius*Math.sin(angle), centerX + i, centerY - radius*Math.sin(angle), 0, 0, 0);
            svg.line(centerY + radius*Math.sin(angle), centerX + i, centerY - radius*Math.sin(angle), centerX + i, 0, 0, 0);
        }
        
        svg.save();
    }
```
### B: D absolutně: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv3/BDAbsolutive.svg
![](https://github.com/martinm1/IV122/blob/master/cv3/BDAbsolutive.png)
### B: D absolutně: Kód:
```java
    public static void BDAbsolutive(double radius, double step){
        int size = 500;
        SVG svg = new SVG(size, size, "BDAbsolutive");
        
        double centerX = size/2;
        double centerY = size/2;
        
        
        for(double i = radius; i > 0; i-=step){
            svg.line(centerX + i*Math.cos(-90* 2*Math.PI/360), centerY + i*Math.sin(-90* 2*Math.PI/360), 
                     centerX + i*Math.cos(-210* 2*Math.PI/360), centerY + i*Math.sin(-210* 2*Math.PI/360), 
                    0, 0, 0);
            
            svg.line(centerX + i*Math.cos(-210* 2*Math.PI/360), centerY + i*Math.sin(-210* 2*Math.PI/360), 
                     centerX + i*Math.cos(-330* 2*Math.PI/360), centerY + i*Math.sin(-330* 2*Math.PI/360), 
                    0, 0, 0);
            
            svg.line(centerX + i*Math.cos(-90* 2*Math.PI/360), centerY + i*Math.sin(-90* 2*Math.PI/360), 
                     centerX + i*Math.cos(-330* 2*Math.PI/360), centerY + i*Math.sin(-330* 2*Math.PI/360), 
                    0, 0, 0);
        }
        
        svg.save();
    }
```
### B: E relativně: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv3/BERelative.svg
![](https://github.com/martinm1/IV122/blob/master/cv3/BERelative.png)
### B: E relativně: Kód:
```java
    public static void turtleDrawNGon(Turtle turtle, double n, double step){
        double angle = (180 - ((n-2)*180/n)) *2*Math.PI/360;
        for(int i = 0; i< n; i++){
            turtle.forward(step);
            turtle.left(angle);
        }
    }
    
    public static void BERelative(double radius, double numberOfLeaves){
        int size = 500;
        SVG svg = new SVG(size, size, "BERelative");
        
        double ngonAngle = (360/(2*numberOfLeaves)) *2*Math.PI/360;
        double angle = (360/numberOfLeaves)*2*Math.PI/360;
        
        Turtle turtle = new Turtle();
        turtle.initTurtle(size/2, size/2, 0, svg);
        turtle.pendown();
        
        for(int leaf = 0; leaf < numberOfLeaves; leaf ++){
            turtleDrawNGon(turtle, numberOfLeaves, radius*Math.sin(ngonAngle));
            turtle.left(angle);
        }
        
        svg.save();
    }
```
# C) Želví grafika a fraktály
### C: Zadání:
S  využitím  implementace  A)  vytvořte  programy  pro  vykreslování  fraktálů.  Soustřeďte se primárně na Pětiúhelníkovou vločku, pro rozcvičení je ale vhodné začít prvním řádkem. Hilbertova křivka a Anklet jsou bonusové příklady. Vstupem programu je ve všech případech „hloubka zanořeníˇ obrazce.
### C: Keř: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv3/C1.svg
![](https://github.com/martinm1/IV122/blob/master/cv3/C1.png)
### C: Keř: Kód:
```java
    public static void C1(SVG svg, Turtle turtle, int numberOfIterations, double step){
        
        boolean save = false;
        if(turtle == null|| svg == null){
            int size = 500;
            svg = new SVG(size, size, "C1");
            turtle = new Turtle();
            turtle.initTurtle(size/2, size/2 +200, 0, svg);
            turtle.left(90* 2*Math.PI/360);
            turtle.pendown();
            save = true;
        }
        turtle.forward(step);
        
        if(numberOfIterations > 0){
            turtle.left(45* 2*Math.PI/360);
            C1(svg, turtle, numberOfIterations - 1, step/2);
            
            turtle.right(45* 2*Math.PI/360);
            turtle.right(45* 2*Math.PI/360);
            C1(svg, turtle, numberOfIterations - 1, step/2);
            
            turtle.left(45* 2*Math.PI/360);
        }
        turtle.forward(-step);
        
        if(save) svg.save();
    }
```