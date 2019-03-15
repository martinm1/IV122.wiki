# A) Hrátky s čísly
## A1:  
Které z přirozených čísel menších než 10000 má nejvíce dělitelů? Je odpověď na tuto otázku jednoznačná?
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