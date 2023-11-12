

Conclusion: <Concluding remarks, how many sub-goals have been met (0-9), and whether the exercise is "ok" (goals achieved > 6) or sent to "external review" >

Note! If exercise goals are met, but formal criteria are not. The reviewer group must subtract 1 point per missing formal criteria.

Exercise goals:

Goal 1: At kunne initiere drivers
1) Init GPIO Interfaces. ok
2) Init af MAJ, MIN & CDev. ok
3) Errorhandling ok

Gruppen får initieret drivers. Der er tildelt Major og Minor numbers. Errorhandling er lavet inde i funktionerne, dette er mindre fordelsagtig når der skal laves drivere der initiere mere en en ting per major nummer. Men til denne opgave er det fint. (3/3)

Goal 2: Implementering af file operations
1) Implementering og test. ikke ok
2) Implementering af read. ok
3) Implementering af Write ok
Der er implementeret korrekte read/write funktioner, der mangler lidt dokumentation på at det virker i form af screenshots el. Men koden ser ud til at virke. (2/3)

Goal 3: At anvende drivere
1) Indsætte drivere og oprette minor/major. ok
2) Anvende f-pos. ok
3) Anvende Kernel log til at dokumentere drivers. ikke ok
Deres drivers fungerer som de skal, der mangler dokumentation på at det har været oppe at kører. f-pos virker. (2/3)

Formal criteria

Code snippets (/)
Full source code + Makefile in repo (/)
Pictures/screen dumps to document tests (x)
Test results are commented (/)

Feedback: Total Score: 6/9

Jeg savner dokumentation på at det har kørt på jeres RPI. Screenshots af terminalen. Og der er ikke mange kommentarer i koden, det havde ikke været nemt at forstå hvis jeg ikke selv havde lavet opgaverne.