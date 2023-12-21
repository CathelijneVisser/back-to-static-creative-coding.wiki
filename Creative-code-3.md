![image](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/3218506b-002b-4b38-ab68-fac0cd0c3431)

## Analyseren


### Inspiratie:
Tessa
gradients
https://www.pinterest.com/pin/698972804688322357/
https://www.pinterest.com/pin/294774738121906189/
https://www.pinterest.com/pin/670614200784086713/
https://www.pinterest.com/pin/2674081021769525/

glitzy
https://www.pinterest.com/pin/926052742103790419/
https://www.pinterest.com/pin/556405728973513957/
https://www.pinterest.com/pin/417568196717213368/
https://www.pinterest.com/pin/1055599906447075/

head
https://codepen.io/Pedro-Ondiviela/pen/BaMRQyY

## Ontwerpen

![B553FAC5-DA38-41CA-8686-8ACA2487C6CD](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/3e7a6c4a-826f-42c1-bcc2-9383e1f24486)
![064D76E1-EF31-4570-B4CB-070F36EAF65A](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/aea61b2f-9c8c-41b4-a2b1-afb5d0e6d663)


## Bouwen

Ik heb van code van Sanne t hooft gekopieerd om het hoofd te maken omdat ik daar niet te veel tijd aan kon besteden. Ik door middel van boxshadow te gebruiken maar een div hoeven te gebruiken voor de achtergrond. Ik heb HSL gebruikt voor de kleuren.

```js
box-shadow: 
	-30em 0 hsl(72 100% 50%),
	-30em 5em hsl(240 100% 50%),
	-30em 10em hsl(30 100% 50%),
	-30em 15em hsl(219 100% 50%),
	-30em 20em hsl(102 100% 50%),
	-30em 25em hsl(225 100% 50%),
	-30em 30em hsl(75 100% 50%),
	-30em 35em hsl(210 100% 50%),
	-25em 0 hsl(267 100% 50%),
	-25em 5em hsl(315 100% 50%),
	-25em 10em hsl(165 100% 50%),
	-25em 15em hsl(114 100% 50%),
	-25em 20em hsl(339 100% 50%),
	-25em 25em hsl(234 100% 50%),
	-25em 30em hsl(51 100% 50%),
	-25em 35em hsl(132 100% 50%),
	-20em 0 hsl(213 100% 50%),
	-20em 5em hsl(270 100% 50%),
	-20em 10em hsl(201 100% 50%),
	-20em 15em hsl(168 100% 50%),
	-20em 20em hsl(228 100% 50%),
	-20em 25em hsl(54 100% 50%),
	-20em 30em hsl(318 100% 50%),
	-20em 35em hsl(105 100% 50%),
	-15em 0 hsl(327 100% 50%),
	-15em 5em hsl(237 100% 50%),
	-15em 10em hsl(78 100% 50%),
	-15em 15em hsl(192 100% 50%),
	-15em 20em hsl(341 100% 50%),
	-15em 25em hsl(171 100% 50%),
	-15em 30em hsl(57 100% 50%),
	-15em 35em hsl(231 100% 50%),
	-10em 0 hsl(333 100% 50%),
	-10em 5em hsl(321 100% 50%),
	-10em 10em hsl(216 100% 50%),
	-10em 15em hsl(204 100% 50%),
	-10em 20em hsl(24 100% 50%),
	-10em 25em hsl(174 100% 50%),
	-10em 30em hsl(135 100% 50%),
	-10em 35em hsl(60 100% 50%),
	-5em 0 hsl(195 100% 50%),
	-5em 5em hsl(177 100% 50%),
	-5em 10em hsl(108 100% 50%),
	-5em 15em hsl(180 100% 50%),
	-5em 20em hsl(138 100% 50%),
	-5em 25em hsl(81 100% 50%),
	-5em 30em hsl(27 100% 50%),
	-5em 35em hsl(111 100% 50%),
	0 5em hsl( 123 100% 50%),
	0 10em hsl(324 100% 50%),
	0 15em hsl( 153 100% 50%),
	0 20em hsl(42 100% 50%),
	0 25em hsl(150 100% 50%),
	0 30em hsl(273 100% 50%),
	0 35em hsl(293 100% 50%),
	5em 0 hsl(345 100% 50%),
	5em 5em hsl(87 100% 50%),
	5em 10em hsl(358 100% 50%),
	5em 15em hsl(284 100% 50%),
	5em 20em hsl(351 100% 50%),
	5em 25em hsl(156 100% 50%),
	5em 30em hsl(309 100% 50%),
	5em 35em hsl(45 100% 50%),
	10em 0 hsl(287 100% 50%),
	10em 5em hsl(296 100% 50%),
	10em 10em hsl(276 100% 50%),
	10em 15em hsl(69 100% 50%),
	10em 20em hsl(348 100% 50%),
	10em 25em hsl(312 100% 50%),
	10em 30em hsl(159 100% 50%),
	10em 35em hsl(299 100% 50%),
	15em 0 hsl(279 100% 50%),
	15em 5em hsl(336 100% 50%),
	15em 10em hsl(3 100% 50%),
	15em 15em hsl(147 100% 50%),
	15em 20em hsl(63 100% 50%),
	15em 25em hsl(39 100% 50%),
	15em 30em hsl(99 100% 50%),
	15em 35em hsl(281 100% 50%),
	20em 0 hsl(84 100% 50%),
	20em 5em hsl(252 100% 50%),
	20em 10em hsl(66 100% 50%),
	20em 15em hsl(156 100% 50%),
	20em 20em hsl(183 100% 50%),
	20em 25em hsl(12 100% 50%),
	20em 30em hsl(249 100% 50%),
	20em 35em hsl(6 100% 50%),
	25em 0 hsl(302 100% 50%),
	25em 5em hsl(126 100% 50%),
	25em 10em hsl(96 100% 50%),
	25em 15em hsl(255 100% 50%),
	25em 20em hsl(36 100% 50%),
	25em 25em hsl(120 100% 50%),
	25em 30em hsl(144 100% 50%),
	25em 35em hsl(305 100% 50%),
	30em 0 hsl(258 100% 50%),
	30em 5em hsl(246 100% 50%),
	30em 10em hsl(330 100% 50%),
	30em 15em hsl(159 100% 50%),
	30em 20em hsl(9 100% 50%),
	30em 25em hsl(243 100% 50%),
	30em 30em hsl(48 100% 50%),
	30em 35em hsl(15 100% 50%),
	35em 0 hsl(186 100% 50%),
	35em 5em hsl(261 100% 50%),
	35em 10em hsl(33 100% 50%),
	35em 15em hsl(141 100% 50%),
	35em 20em hsl(90 100% 50%),
	35em 25em hsl(162 100% 50%),
	35em 30em hsl(18 100% 50%),
	35em 35em hsl(207 100% 50%),
	40em 0 hsl(290 100% 50%),
	40em 5em hsl(129 100% 50%),
	40em 10em hsl(117 100% 50%),
	40em 15em hsl(222 100% 50%),
	40em 20em hsl(198 100% 50%),
	40em 25em hsl(189 100% 50%),
	40em 30em hsl(21 100% 50%),
	40em 35em hsl(264 100% 50%);
```

Ik heb ```js mix-blend-mode: difference; ``` gebruikt om de kleuren te laten mengen.
En ik heb met keyframes de ademhaling gestimuleerd.

## Bronnen