# Programming spike #1
<img width="846" alt="image" src="https://github.com/Tristandemuijnck/back-to-static-creative-coding/assets/43402897/a50e7cea-61bf-4248-a2e2-f49f14030301">

<img width="846" alt="image" src="https://github.com/Tristandemuijnck/back-to-static-creative-coding/assets/43402897/b1848356-6f29-4064-a8a0-6b981c9eae0a">

<img width="846" alt="image" src="https://github.com/Tristandemuijnck/back-to-static-creative-coding/assets/43402897/83b5c929-09d9-445f-94d2-1cb53660157c">

Ik heb ervoor gekozen om het eerste design te maken. Het tweede design was niet mogelijk om binnen een week te maken.

## Bouwen
Ik ben de bouwfase begonnen met het opzetten van benodigde html elementen. Deze bestaat uit 2 images en een heading. De images moeten als het ware over elkaar heen liggen om ervoor te zorgen dat de galaxy image naar het midden gaat en de wormhole image vanuit datzelfde punt naar buiten vergroot. Dit heb ik gedaan met een `position: absolute`.

Deze programming spike kreeg ik als prompt een scroll animation, daarom gebruik ik de GSAP ScrollTrigger plugin. Deze kijkt naar waar de user zich bevindt op de website op het gebied van scrollen. Vervolgens kan ik hier animaties aan hangen, zodat bijvoorbeeld de wormhole pas in beeld komt nadat de galaxy weg is. Ook kan ik de heading pas laten zien als de wormhole een scale heeft van 7.

```javascript
let rotate = gsap
        .timeline({
            scrollTrigger: {
                trigger: ".galaxy",
                pin: true,
                scrub: 1,
                start: "top top",
                end: "+=2500",
                // markers: true,
            },
        })
        .to(".galaxy img", {
            rotation: 360,
            duration: 1,
            ease: "none",
            scale: 0,
        })
```


# Programming spike #3
<img width="700" alt="image" src="https://github.com/Tristandemuijnck/back-to-static-creative-coding/assets/43402897/a5e2b38f-f2a6-4147-9d4e-5cbc06754317">

<img width="640" alt="image" src="https://github.com/Tristandemuijnck/back-to-static-creative-coding/assets/43402897/24272847-39eb-4ee0-aeb3-9d8a37d9ce8c">




