Odkaz na projekt: https://github.com/martinm1/IV122/tree/master/cv11 \
Odkaz na zadání: https://www.fi.muni.cz/~xpelanek/IV122/zadani/zadani-analyza-dat.pdf

### A: Lineární regrese: Komentář:
Vypočtené hodnoty se liší od původních hodnot, to je způsobeno nedostatečně jemným průzkumem sklonu přímky (použité nastavení jsem zvolil, aby se původní a výsledná přímka nepřekryly a na obrázku je bylo možné odlišit). Velké množství dat vede ke zpřesnění, šum k znepřesnění. Odlehlé hodnoty hrají velkou roli při menším množství dat.
### A: Lineární regrese: Obrázek:
https://github.com/martinm1/IV122/blob/master/cv11/ALinearRegression.png
![](https://github.com/martinm1/IV122/blob/master/cv11/ALinearRegression.png)
### A: Lineární regrese: Kód:
```java
    public static double[] generatePointsX(int n, double size){
        Random r = new Random();
        
        double[] pointsX = new double[n];
                
        for(int i = 0; i < n; i++){
            pointsX[i] = r.nextDouble();
            pointsX[i]*=size;
        }
        return pointsX;
    }
    
    public static double[] generatePointsYLine(double a, double b, double[] pointsX, double sigma){
        Random r = new Random();
        
        double[] pointsY = new double[pointsX.length];
        
        for(int i = 0; i < pointsX.length; i++){
            pointsY[i] = r.nextGaussian()*sigma+(a*pointsX[i]+b);
        }
        return pointsY;
    }
    
    public static ColorProcessor drawLine(ColorProcessor ip, double a, double b, double c, double tolerance, int[] pixelRGBinner){
        int w = ip.getWidth();
        int h = ip.getHeight();
        
        
        for (int x = 0; x < w; x++)
        {
            for (int y = 0; y < h; y++)
            {
                if(Math.abs((a*x + b*y + c)/Math.sqrt(a*a+b*b)) < tolerance)
                        ip.putPixel(x, y, pixelRGBinner);
            }
        }
        return ip;
    }
    
    public static double SSE(double a, double b, double[] pointsX, double[] pointsY){
        double sum = 0;
        for(int i = 0; i < pointsX.length; i++){
            sum += (pointsY[i] - (a*pointsX[i] + b))*(pointsY[i] - (a*pointsX[i] + b));
        }
        return sum;
    }
    
    public static void ALinearRegression(double a, double b, int n, double sigma, int size, double step){
        
        int w = size;
        int h = size;
        
        ColorProcessor ip = new ColorProcessor(w, h);
        
        int[] pixelRGB = new int[3];
        
        pixelRGB[0] = 255;
        pixelRGB[1] = 255;
        pixelRGB[2] = 255;
        
        int[] pixel1RGB = new int[3];
        
        pixel1RGB[0] = 0;
        pixel1RGB[1] = 0;
        pixel1RGB[2] = 255;
        
        int[] pixel2RGB = new int[3];
        
        pixel2RGB[0] = 0;
        pixel2RGB[1] = 0;
        pixel2RGB[2] = 0;
        
        //generate data
        double[] pointsX = generatePointsX(n, size);
        double[] pointsY = generatePointsYLine(a, b, pointsX, sigma);
        
        
        //draw data
        for (int x = 0; x < w; x++)
        {
            for (int y = 0; y < h; y++)
            {
                ip.putPixel(x, y, pixelRGB);
            }
        }
        
        for(int i = 0; i < n; i++){
            if(pointsX[i] >= 0 && pointsX[i] < size && pointsY[i] >= 0 && pointsY[i] < size){
                ip.putPixel((int) Math.floor(pointsX[i]),(int) Math.floor(pointsY[i]), pixel1RGB);
            }
        }
        
        ip = drawLine(ip, a, -1.0, b, 1.0, pixel2RGB);
        
        //grid search
        
        double bestSSE = Double.MAX_VALUE;
        double opta = 0.0;
        double optb = 0.0;
        
        for(double newa = 0.0; newa < size; newa+=step){
            for(double newb = 0.0; newb < size; newb+=step){
                if(SSE(newa, newb, pointsX, pointsY) < bestSSE){
                    opta = newa;
                    optb = newb;
                    bestSSE = SSE(newa, newb, pointsX, pointsY);
                }
            }
        }
        
        //draw result
        ip = drawLine(ip, opta, -1.0, optb, 1.0, pixel1RGB);
        
        //save
        ImagePlus img = new ImagePlus("image", ip);
        //img.show();
        FileSaver fs = new FileSaver(img);
        fs.saveAsPng("ALinearRegression.png");
    }
```