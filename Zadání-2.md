Odkaz na projekt: https://github.com/martinm1/IV122/tree/master/cv2 
# A) Generování kombinací, permutací, variací
### A: Zadání:
•Vstup: seznam, přirozené číslo k
•Výstup: výpis všech permutací, k prvkových kombinací (s opakováním), k prvkových variací (s opakováním)
### A: Kód: Permutace:
```java
    public static ArrayList permutations(ArrayList list, ArrayList tupleList){
        ArrayList finalList = new ArrayList();
        if(list.isEmpty()) {
            finalList.add(tupleList);
        }
        
        for(int i = 0; i < list.size(); i++){
            ArrayList tupleList1 = new ArrayList();
            tupleList1.addAll(tupleList);
            tupleList1.add(list.get(i));
            
            ArrayList list1 = new ArrayList();
            list1.addAll(list);
            list1.remove(i);
            
            finalList.addAll(permutations(list1, tupleList1));
        }
        return finalList;
    }
```
### A: Kód: Variace:
```java
    public static ArrayList variations(ArrayList list, ArrayList tupleList, int k){
        ArrayList finalList = new ArrayList();
        if(k==0) {
            finalList.add(tupleList);
            return finalList;
        }
        
        for(int i = 0; i < list.size(); i++){
            ArrayList tupleList1 = new ArrayList();
            tupleList1.addAll(tupleList);
            tupleList1.add(list.get(i));
            
            ArrayList list1 = new ArrayList();
            list1.addAll(list);
            list1.remove(i);
            
            finalList.addAll(variations(list1, tupleList1, k-1));
        }
        return finalList;
    }
```
### A: Kód: Variace s opakováním:
```java
    public static ArrayList variationsWithRepetition(ArrayList list, ArrayList tupleList, int k){
        ArrayList finalList = new ArrayList();
        if(k==0) {
            finalList.add(tupleList);
            return finalList;
        }
        
        for(int i = 0; i < list.size(); i++){
            ArrayList tupleList1 = new ArrayList();
            tupleList1.addAll(tupleList);
            tupleList1.add(list.get(i));
            
            finalList.addAll(variationsWithRepetition(list, tupleList1, k-1));
        }
        return finalList;
    }
```
### A: Kód: Kombinace:
```java
    public static ArrayList combinations(ArrayList list, ArrayList tupleList, int k){
        ArrayList finalList = new ArrayList();
        if(k==0) {
            finalList.add(tupleList);
            return finalList;
        }
        
        if(!list.isEmpty()){
            ArrayList list1 = new ArrayList();
            list1.addAll(list);
            list1.remove(0);

            ArrayList tupleList1 = new ArrayList();
            tupleList1.addAll(tupleList);
            tupleList1.add(list.get(0));

            ArrayList tupleList2 = new ArrayList();
            tupleList2.addAll(tupleList);


            finalList.addAll(combinations(list1, tupleList1, k-1));
            finalList.addAll(combinations(list1, tupleList2, k));
        }
        
        return finalList;
    }
```
### A: Kód: Kombinace s opakováním:
```java
    public static ArrayList combinationsWithRepetition(ArrayList list, ArrayList tupleList, int k){
        ArrayList finalList = new ArrayList();
        if(k==0) {
            finalList.add(tupleList);
            return finalList;
        }
        
        if(!list.isEmpty()){
            ArrayList list1 = new ArrayList();
            list1.addAll(list);
            list1.remove(0);
            
            for(int i=1;i<=k;i++){
                ArrayList tupleList1 = new ArrayList();
                tupleList1.addAll(tupleList);
                for(int j=0; j<i;j++){
                    tupleList1.add(list.get(0));
                }
                finalList.addAll(combinationsWithRepetition(list1, tupleList1, k-i));
            }

            ArrayList tupleList2 = new ArrayList();
            tupleList2.addAll(tupleList);
            
            finalList.addAll(combinationsWithRepetition(list1, tupleList2, k));
        }
        
        return finalList;
    }
```
# B) Pascalův trojúhelník
### B: Zadání:
Vstup: n, d
Výstup: Prvních n řádků Pascalova trojúhelníku, přičemž však nevypisujeme přímo čísla, ale znázorňujeme zbytek po dělení d.
Výstup zpracujte jako obrázek, zkuste najít vstupy, které dávají zajímavý výstup.
### B: Kód:
```java
    public static void pascalTriangle(int h, int d){
        if(d>256) d=256;
        int w = 2*h+1;
        
        BigDecimal[][] field = new BigDecimal[w][h];
        for (int x = 0; x < w; x++)
        {
            for (int y = 0; y < h; y++)
            {
                field[x][y]=new BigDecimal(0);
            }
        }
        
        field[w/2][0]=new BigDecimal(1);
        
        for (int y = 1; y < h; y++)
        {
            for(int x = w/2 - y; x <= w/2 + y; x += 2)
            {
                field[x][y] = field[x-1][y-1].add(field[x+1][y-1]);
            }
            for(int x = w/2 - y+1; x <= w/2 + y-1; x += 2)
            {
                field[x][y] = new BigDecimal(2*d);
            }
        }
        
        for (int x = 0; x < w; x++)
        {
            for (int y = 0; y < h; y++)
            {
                //System.out.print(" "+field[x][y]+" ");
            }
            //System.out.print("\n");
        }
        
        ColorProcessor ip = new ColorProcessor(w, h);
        
        
        int[] pixelRGB = new int[3];
        
        pixelRGB[0] = 0;
        pixelRGB[1] = 0;
        pixelRGB[2] = 0;
        
        for (int x = 0; x < w; x++)
        {
            for (int y = 0; y < h; y++)
            {
                pixelRGB[0] = 0;
                
                pixelRGB[2] = (int)((255/d)*field[x][y].remainder(new BigDecimal(d)).intValue());
                
                if(pixelRGB[2] == 0 && !field[x][y].equals(new BigDecimal(2*d)) && x >= w/2 - y && x <= w/2 + y){
                    pixelRGB[0] = 255;
                }
                
                
                ip.putPixel(x, y, pixelRGB);
            }
        }
        ImagePlus img = new ImagePlus("image", ip);
        //img.show();
        FileSaver fs = new FileSaver(img);
        fs.saveAsPng("pascalTriangle.png");
    }
```