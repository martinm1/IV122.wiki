# A) Hrátky s čísly
## A1:  
Zadání: Které z přirozených čísel menších než 10000 má nejvíce dělitelů? Je odpověď na tuto otázku jednoznačná?
### A1: Výsledky:
Číslo s největším počtem dělitelů je 9240.\
Počet dělitelů tohoto čísla je 63.\
Číslo není jednoznačné.
### A1: Kód:
    public static int getNumOfDivisors(int i){
        int numOfDivisorsOfI = 0;
        for(int j = 1; j < i; j++){
                if(i % j == 0) numOfDivisorsOfI++;
        }
        return numOfDivisorsOfI;
    }

    public static void one(){
        int number = 1;
        int maxNumOfDivisors = 0;
        boolean unambiguous = true;
        
        for(int i = 1; i < 10000; i++){
            int numOfDivisorsOfI = getNumOfDivisors(i);

            if (numOfDivisorsOfI >= maxNumOfDivisors){
                number = i;
                if (numOfDivisorsOfI == maxNumOfDivisors){
                    unambiguous = false;
                }
                if (numOfDivisorsOfI > maxNumOfDivisors){
                    unambiguous = true;
                }
                maxNumOfDivisors = numOfDivisorsOfI;
            }
        }
        
        System.out.println("1 : cislo s nejvetsim poctem delitelu: " + number);
        System.out.println("1 : pocet delitelu toho cisla: " + maxNumOfDivisors);
        System.out.println("1 : cislo je jednoznacne: " + unambiguous);
    }
        
        System.out.println("1 : cislo s nejvetsim poctem delitelu: " + number);
        System.out.println("1 : pocet delitelu toho cisla: " + maxNumOfDivisors);
        System.out.println("1 : cislo je jednoznacne: " + unambiguous);
    }

## A2: 
Zadání: Některá  čísla  jdou  vyjádřit  jako  součet  tří  druhých  mocnin  přirozených  čísel,  například 964 = 6^2+ 12^2+ 28^2. Jiná takto vyjádřit nejdou, například číslo 7. Kolik přirozených čísel menších než 1000 takto vyjádřit nejde?
### A2: Výsledky:
Počet takových čísel je 200.
### A2: Kód:
    public static boolean canBeDecomposed(int i){
        boolean canBeDecomposed = false;
        for(int j = 1; j < Math.sqrt(i); j++){
            for(int k = 1; k < Math.sqrt(i); k++){
                for(int l = 1; l < Math.sqrt(i); l++){
                    if (i == j*j + k*k + l*l)
                        canBeDecomposed = true;
                }
            }
        }
        return canBeDecomposed;
    }

    public static void two(){
        int numOfNumbersCannotBeDecomposed = 0;
        
        
        for(int i = 1; i < 1000; i++){
            if(!canBeDecomposed(i))
                numOfNumbersCannotBeDecomposed++;
        }
        System.out.println("2 : pocet cisel: " + numOfNumbersCannotBeDecomposed);
    }