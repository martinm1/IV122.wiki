Odkaz na projekt: https://github.com/martinm1/IV122/tree/master/cv12 \
Odkaz na zadání: https://www.fi.muni.cz/~xpelanek/IV122/zadani/zadani-bludiste-reseni.pdf

### A: Číselné bludiště: vstupy:
```
bludiste4.txt
2 2 2 1
2 3 3 3
3 3 1 3
3 1 1 0

bludiste5-1.txt
3 1 1 2 3
2 2 1 2 3
2 1 4 4 1
3 1 4 2 4
3 1 2 3 0

bludiste5-2.txt
1 2 3 1 1
1 3 4 1 1
1 1 3 1 4
1 3 4 2 2
3 1 3 1 0

bludiste10.txt
9 7 9 4 1 3 4 2 8 8
2 5 8 8 1 2 5 1 2 2
3 8 2 6 8 9 5 9 1 2
4 1 4 9 9 7 5 9 5 3
6 9 3 5 1 3 6 7 2 8
1 2 9 9 2 8 9 9 5 9
3 9 5 6 4 9 7 9 1 4
7 9 6 1 7 6 2 5 4 7
1 4 1 2 2 5 1 5 2 6
2 4 6 3 3 3 2 2 9 0
```
### A: Číselné bludiště: výsledky:
```
------------
A: bludiste4.txt
(0, 0)(0, 2)(2, 2)(3, 2)(3, 3)
nejkratsi cesta je jednoznacna
------------
------------
A: bludiste5-1.txt
(0, 0)(3, 0)(3, 3)(3, 1)(4, 1)(4, 2)(4, 4)
nejkratsi cesta je jednoznacna
------------
------------
A: bludiste5-2.txt
(0, 0)(1, 0)(2, 0)(3, 0)(4, 0)(4, 3)(4, 4)
(0, 0)(1, 0)(1, 1)(4, 1)(4, 0)(4, 3)(4, 4)
nejkratsi cesta neni jednoznacna
------------
------------
A: bludiste10.txt
(0, 0)(9, 0)(9, 2)(3, 2)(3, 6)(8, 6)(9, 6)(9, 4)(9, 7)(9, 9)
(0, 0)(0, 9)(0, 1)(0, 8)(8, 8)(8, 6)(9, 6)(9, 4)(9, 7)(9, 9)
nejkratsi cesta neni jednoznacna
------------
```
### A: Číselné bludiště: Kód:
```java
```