![image](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/61a3c8e1-21e3-4e44-9cc8-be02a040940d)

## analyseren

https://en.wikipedia.org/wiki/Grotesque 
Ik heb opgezocht wat grotesqu betekent. Het houdt in dat iets raar of gek is.

Ik heb wat inspiratie opgezocht voor abstract gradient

https://www.pinterest.com/pin/294774738121906189/
https://www.pinterest.com/pin/1069042030275344703/
https://www.pinterest.com/pin/230387337180317405/
https://www.pinterest.com/pin/2955555999294758/
https://www.pinterest.com/pin/1196337390390012/
https://www.pinterest.com/pin/1829656088081408/
https://www.pinterest.com/pin/983614374847236239/
https://www.pinterest.com/pin/236931630389337435/
https://www.pinterest.com/pin/450641506474955779/

## Ontwerpen

![5E569CD6-8A3E-4D22-A40D-3D54F0748F12](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/ff196696-20f9-4519-829c-04536284c044)
Ik heb eerst 3 idee geschetst.

![74970B0A-3356-427E-8D84-5BE32D58DACD](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/8da73034-0ee5-4772-9590-edd38652e0a3)
Ik heb deze optie gekozen.

![D2B96065-7725-41F7-BC45-90A897DB1A2E](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/8c8a8349-a513-40b3-9009-9a1af0f5570a)
Ik heb er een breakdown voor gemaakt.

## Bouwen 

Ik heb de sections een after gegeven waarin als background een gradient zit. Die positioneer ik om de section met position relative en absoltue en top en left. Daarna veberg ik alles behalve de randjes met z index. Via keyframes animeer ik het gradient.

``` js
@keyframes gradient {
		0% {
			background-position: 0%;
		}
		50% {
			background-position: 100%;
		}
		100% {
			background-position: 0%;
		}
	}
```

## Bronnen

https://blurha.sh/

https://meshgradient.com/?w=eyJzIjpbWy0wLjY3NDU2MTQwMzUwODc3MTgsLTAuMjU2NzI1MTQ2MTk4ODMwNDddLFstMC4yNzc0ODUzODAxMTY5NTksMC4xMDQ2NzgzNjI1NzMwOTk1OV0sWzAuOTQ5NDE1MjA0Njc4MzYzLC0wLjY2MDIzMzkxODEyODY1NTFdLFswLjM4Mjc0ODUzODAxMTY5NTk1LDAuODgyNDU2MTQwMzUwODc3NV0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF1dLCJkIjpbWy0wLjg1LC0wLjldLFstMC45NSwwLjldLFswLjg1LC0wLjldLFswLjk1LDAuOV0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF0sWzAsMF1dLCJwIjo0fQ%3D%3D&c=eyJ0bCI6IiMwOThkYWUiLCJ0ciI6IiNjMjQyNWMiLCJibCI6IiM5NGViYTIiLCJiciI6IiM3RUIxQTgifQ%3D%3D

https://codepen.io/mike-schultz/pen/NgQvGO

https://css-tricks.com/gradient-borders-in-css/

https://codyhouse.co/nuggets/css-gradient-borders

https://uigradients.com/#PunYeta






