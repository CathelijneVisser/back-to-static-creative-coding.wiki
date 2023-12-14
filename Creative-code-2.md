![image](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/1ac7e6ff-8dba-42f2-a359-a72cd87b4d05)

## Analyseren


https://nl.pinterest.com/pin/480055641544401850/

https://nl.pinterest.com/pin/216454325832430806/

https://nl.pinterest.com/pin/712835447288664901/

https://nl.pinterest.com/pin/311241024262380821/

https://nl.pinterest.com/pin/36169603250735125/

https://nl.pinterest.com/pin/932174822855994722/

## Ontwerpen

![3D35B8BC-D6B2-43EC-81B1-EA3DBDD673C0](https://github.com/CathelijneVisser/back-to-static-creative-coding/assets/112855711/086a16ff-1ce1-4c2e-a2ec-b72ce8a391f1)


## Bouwen

Ik heb de library gsap gebruikt om mijn ufo te laten wobbelen en mijn astronaut rondjes te laten draaien als je er met de ufo tegen aan vliegt. 

Ik heb de ufo laten wobbelen door timeline te gebbruiken. Yoyo zorgt ervoor dat het heen en weer gaat.

```js
const tl = gsap.timeline({repeat: -1, yoyo: true, onRepeat: () => {tl.invalidate()}});

        tl.to(".ufo", {rotate: "30", duration: 3, ease: "none"})
        tl.to(".ufo", {rotate: "-30", duration: 3, ease: "none"})

```

Ik heb dit gedaan door er voor te zorgen dat mijn ufo versleepbaar is via draggable.
hitTest check of de ufo tegen de astronaut aan is gekomen.
Dan roep ik een finctie aan waarin de astronaut door middel van gsap.from gaat draaien.

```js
 Draggable.create(".ufo", { 
            type: "x,y", 
            onDragEnd: function (e) { 
                if (this.hitTest(".astronaut")) {    
                    spin()         
                }
            }
        })
        function spin(){
            gsap.from(".astronaut", { rotation: 360, duration: 2, repeat: -1, ease: "none",})
        }
```

## Integreren

Om in vercel gsap te kunnen gebruiken heb ik in mijn .npmrc file het volgende stuk code gezet.

```js
always-auth=true
@gsap:registry=https://npm.greensock.com
//npm.greensock.com/:_authToken=${PRIVJS_TOKEN}
```


## Bronnen

https://www.youtube.com/watch?v=4Mp-EQnJSTw&ab_channel=Syntax
https://kit.svelte.dev/docs/page-options
https://gsap.com/docs/v3/Installation
https://gsap.com/docs/v3/Installation/guides/Club%20GSAP%20&%20Vercel
https://gsap.com/community/forums/topic/32951-tweenmaxto-vs-gsapto/
https://gsap.com/docs/v3/GSAP/Timeline/repeat()/
https://www.shecodes.io/athena/18058-how-to-use-a-function-to-change-the-value-of-a-global-variable-in-javascript
https://gsap.com/community/forums/topic/22621-linearease-replacement/
https://gsap.com/docs/v3/Plugins/Draggable
https://gsap.com/docs/v3/Plugins/Observer
https://gsap.com/docs/v3/Plugins/Draggable/static.hitTest()/
https://gsap.com/community/forums/topic/30333-make-an-element-rotate-back-and-forth-and-back-and-forth/