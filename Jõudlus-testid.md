Jõudlus testide tegemisel on kasutatud keskkonda http://loadimpact.com/.
![Testi andmed](http://i.imgur.com/SAyk0B7.png)

Testimisel on simuleeritud 25 kasutaja tegevust. Test kestab kokku 5 minutit ja kokku tehti 438 päringut.

![Kasutajate aktiivsus ja ajad](http://i.imgur.com/T5d8YLJ.png)

Ülemisel pildil on näha nende 25 virtuaalse kasutajate liitumie arv ja siis iga kasutaja esimesele päringule keskmine vastuse saamise aeg. Aegade keskmised on üsnagi stabiilselt 700 ms juures, kuid kahel korral, 7 virtuaalse kasutaja ja 18 liitumisel testi suurenes päringule vastamise aeg peaaegu sekundile. Samas jääb arusaamatuks miks selline hetkeline tõus. Peale 25 kasutaja tegevust, lülitati neid välja ja aeg jäi siiski samadesse piiridess, nagu olid juba eelpool.

![Keskmised ajad eri piirkondadest ja nende õnnestumiste arv](http://i.imgur.com/9iU0Bhr.png)

Tabelist on näha, et ebaõõnestunud laadimisi pole ja success rating on 100%. Veel on eri objektide laadimiste ajad eri piirkondades samad, nii world kui ka Portland US.