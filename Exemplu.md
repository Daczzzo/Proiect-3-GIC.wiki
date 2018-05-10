5
S
AB
A
aaAbbb
A
lambda(care in fisier este notat cu diez)
B
ccBd
B
ccd
.Cuvantul introdus este aabbbccd. Programul va intra in S si se va inlocui cu literele mari AB cu ajutorul functiei inserare. Apoi programul va vedea ca prima litera mare din noul cuvant este A, care va fi inlocuit cu aaAbbb, deci noul cuvant este aaAbbbB. Dupa vede tot litera mare A, care nu se va inlocui cu aabbb pentru ca lungimea cuvantului este prea mare fata de cel pe care il verificam=> se va inlocui cu lambda (#). Deci, avem cuvantul aabbbB. Litera B se va inlocui apoi cu ccBd, cuvantul fiind prea mare, deci programul se intoarce recursiv la ccd, deci cuvantul obtinut va fi aabbbccd, care este cuvantul introdus de la tastatura. Rezulta, cuvantul aabbbccd este acceptat de aceasta gramatica independenta de context. 