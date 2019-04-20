Odkaz na projekt: https://github.com/martinm1/IV122/tree/master/cv8 \
Odkaz na zadání: https://www.fi.muni.cz/~xpelanek/IV122/zadani/zadani-lingebra.pdf

### A: Afinní transformace: Kód:
```java
package com.mycompany.cv8;

/**
 *
 * @author xmejzli2
 */
public class MyMatrixUtils {
    public static double[][] multiplyMatrices(double[][] A, double B[][]){
        double[][] C = new double[A.length][B[0].length];
        
        for(int i = 0; i < A.length; i++){
            for(int k = 0; k < B[0].length; k++){
                C[i][k] = 0;
                for(int j = 0; j < A[0].length; j++){
                    C[i][k] += (A[i][j]*B[j][k]);
                }
            }
        }
        return C;
    }
    
    public static double[][] rotation(double angle){
        double a = angle * 2*Math.PI/360;
        return new double[][]{
            {Math.cos(a), -Math.sin(a), 0}, 
            {Math.sin(a), Math.cos(a) , 0}, 
            {0,           0           , 1}
        };
    }
    
    public static double[][] translation(double[] t){
        return new double[][]{
            {1, 0, t[0]}, 
            {0, 1, t[1]}, 
            {0, 0, 1   }
        };
    }
    
    public static double[][] scaling(double[] s){
        return new double[][]{
            {s[0], 0   , 0}, 
            {0   , s[1], 0}, 
            {0   , 0   , 1}
        };
    }
    
    public static double[][] shear(double k){
        return new double[][]{
            {1, k, 0}, 
            {0, 1, 0}, 
            {0, 0, 1}
        };
    }
    
    public static double[][] combine(double[][][] transformations){
        double[][] result = new double[][]{
            {1, 0, 0},
            {0, 1, 0},
            {0, 0, 1}
        };
        for(int i = 0; i < transformations.length; i++){
            result = multiplyMatrices(transformations[i], result);
        }
        return result;
    }
}


```
### A1: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv8/A1.svg
![](https://github.com/martinm1/IV122/blob/master/cv8/A1.png)
### A1: Kód:
```java
    public static SVG drawNgon(SVG svg, double[][][] points, double startX, double startY){
        for(int i = 0; i < points.length; i++){
            svg.line(points[i][0][0] + startX, points[i][1][0] + startY, 
                    points[(i+1)%points.length][0][0] + startX, points[(i+1)%points.length][1][0] + startY
                    , 0, 0, 0);
        }
        return svg;
    }
    
    public static double[][][] square(double side){
        double[][] coordinates1 = new double[][]{
            {0}, {0}, {1}
        };
        
        double[][] coordinates2 = new double[][]{
            {side}, {0}, {1}
        };
        
        double[][] coordinates3 = new double[][]{
            {side}, {side}, {1}
        };
        
        double[][] coordinates4 = new double[][]{
            {0}, {side}, {1}
        };
        double[][][] square = new double[][][]{coordinates1, coordinates2, coordinates3, coordinates4};
        
        return square;
    }
    
    public static double[][][] triangle(double side){
        double[][] coordinates1 = new double[][]{
            {0}, {0}, {1}
        };
        
        double[][] coordinates2 = new double[][]{
            {side}, {0}, {1}
        };
        
        double[][] coordinates3 = new double[][]{
            {side/2}, {Math.sqrt(side*side*(1 - 1/4))}, {1}
        };
        
        double[][][] triangle = new double[][][]{coordinates1, coordinates2, coordinates3};
        
        return triangle;
    }
    
    public static double[][][] someimage(double side){
        double[][] coordinates1 = new double[][]{
            {0}, {0}, {1}
        };
        
        double[][] coordinates2 = new double[][]{
            {side/2}, {Math.sqrt(side*side*(1 - 1/4))}, {1}
        };
        
        double[][] coordinates3 = new double[][]{
            {side}, {0}, {1}
        };
        
        double[][] coordinates4 = new double[][]{
            {side}, {side}, {1}
        };
        
        double[][][] someimage = new double[][][]{coordinates1, coordinates2, coordinates3, coordinates4};
        
        return someimage;
    }
    
    public static double[][][] copyField(double[][][] points){
        double[][][] result = new double[points.length][points[0].length][points[0][0].length];
        
        for(int i = 0; i < points.length; i++){
            for(int j = 0; j < points[0].length; j++){
                for(int k = 0; k < points[0][0].length; k++){
                    result[i][j][k] = points[i][j][k];
                }
            }
        }
        return result;
    }
    
    public static double[][][] transformPoints(double[][] matrix, double[][][] points){
        MyMatrixUtils myutils = new MyMatrixUtils();
        
        double[][][] newpoints = copyField(points);
        
        for(int j = 0; j < points.length; j++){
            newpoints[j] = myutils.multiplyMatrices(matrix, newpoints[j]);
        }
        return newpoints;
    }
    
    public static void A1(double side, int numOfIterations){
        int size = 1000;
        SVG svg = new SVG(size, size, "A1");
        
        double centerX = 500.0;
        double centerY = 500.0;
        
        MyMatrixUtils myutils = new MyMatrixUtils();
        
        double[][][] square = square(side);
        square = transformPoints(myutils.translation(new double[]{-side, -side}), square);
        
        for(int i = 0; i < numOfIterations; i++){
            svg = drawNgon(svg, square, centerX, centerY);

            double[][] rotation = myutils.rotation(20);
            double[][] scaling = myutils.scaling(new double[]{1.1, 1.1});
            double[][] translation = myutils.translation(new double[]{5, 10});
            
            double[][][] composition = new double[][][]{rotation, scaling, translation};
            double[][] finalMatrix = myutils.combine(composition);
            
            square = transformPoints(finalMatrix, square);
        }
        
        svg.save();
    }
```
### A2: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv8/A2.svg
![](https://github.com/martinm1/IV122/blob/master/cv8/A2.png)
### A2: Kód:
```java
    
    public static void A2(double side, int numOfIterations){
        int size = 1000;
        SVG svg = new SVG(size, size, "A2");
        
        double centerX = 500.0;
        double centerY = 500.0;
        
        MyMatrixUtils myutils = new MyMatrixUtils();
        
        double[][][] square = square(side);
        square = transformPoints(myutils.translation(new double[]{-side/2, -side/2}), square);
        
        for(int i = 0; i < numOfIterations; i++){
            svg = drawNgon(svg, square, centerX, centerY);

            double[][] rotation = myutils.rotation(10);
            double[][] scaling = myutils.scaling(new double[]{1.1, 0.8});

            double[][][] composition = new double[][][]{rotation, scaling};
            double[][] finalMatrix = myutils.combine(composition);
            
            square = transformPoints(finalMatrix, square);
        }
        
        svg.save();
    }
```