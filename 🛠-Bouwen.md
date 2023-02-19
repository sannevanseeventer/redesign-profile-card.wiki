
<h3> Bouwfase 1 </h3>
Bij het bouwen in deze fase heb ik de bestanden van mijn oude visitekaartje gekopieerd naar verschillende mapjes.Ik heb nieuwe mappen aangemaakt en hier structuur in toegepast. Ik heb de style.css opnieuw gelinkt, omdat deze nu in een andere map zat in vergelijking met de vorige versie. Vervolgens heb ik mijn HTML code in 3 delen opgesplitst. Het overzetten van mijn oude visitekaartje was nog best een uitdaging, omdat deze eerst niet werkte door het JS deel. Dit is uiteindelijk opgelost.















<h3>HTML</h3>
Ik heb geprobeerd gestructureerd te werken met een nette structuur in de code door middel van comments. In dit volgende voorbeeld zie je de html code voor de team slider en zie je hoe ik met gebruik van comments de structuur overzichtelijk probeer te houden. 
<br>
<br>

```html

  <!--===== TEAM SECTION ======-->

        <section class="team" id="team">
            <h2 class="team__title">Team</h2>

            <div class="team__container container swiper-container">
                <div class="swiper-wrapper">

                    <!--==================== MEES ====================-->
                    <div class="team__card swiper-slide">
                        <img src="assets/mees1.png" alt="" class="team__img">
                        <div class="team__data">
                            <h2 class="team__title">Mees</h2>
                            <h3 class="team__description">meesmw@gmail.com</h3>
                        </div>
                    </div>

                    <!--==================== JESSE ====================-->
                    <div class="team__card swiper-slide">
                        <img src="assets/jesse.png" alt="" class="team__img">
                        <div class="team__data">
                            <h2 class="team__title">Jesse</h2>
                            <h3 class="team__description">jesse?@gmail.com</h3>
                        </div>
                    </div>

                    <!--==================== TIMO ====================-->
                    <div class="team__card swiper-slide">
                        <img src="assets/timo.png" alt="" class="team__img">
                        <div class="team__data">
                            <h2 class="team__title">Timo</h2>
                            <h3 class="team__description">timonathan1@gmail.com</h3>
                        </div>
                    </div>
                </div>
            </div>
        </section>
```

<h3> CSS </h3>
Ook met de CSS heb ik mijn best gedaan om netjes en DRY te werken. Dit vind ik soms nog wel lastig. Ik heb de CSS per section gebouwd en ook met comments overzichtelijk proberen te maken. Ook heb ik gebruik gemaakt van variabelen voor de kleuren. De media queries zijn onderaan de code geschreven. 
<br>
<br>

```css

:root {
    /* COLORS */
    --spat: #7faec5;
    --lg-bg: #fafafa;
    --green: #4ecd5d;
    --darkblue: #384b61;
}
```

<h3> JS</h3>
Ik heb geprobeerd om met Javascript een werkende parallax te maken, maar dit bleek moeilijker dan gedacht. Uiteindelijk is het met wat hulp een beetje gelukt op de mobile versie, maar nog niet zoals ik het in mijn gedachten had. Ik heb de parallax daarom even gelaten voor wat het is, omdat ik anders er teveel in bleef hangen. Hieronder een klein beetje code van de werkende parallax op mobiel:
<br>
<br>

```js

const container = document.querySelector('section.hero')
const containerBox = container.getBoundingClientRect()

const city = document.querySelector('#city')
const water = document.querySelector('#water')
const bergje4 = document.querySelector('#bergje4')
const bergje3 = document.querySelector('#bergje3')
const bergje2 = document.querySelector('#bergje2')
const grond2 = document.querySelector('#grond')


window.addEventListener('scroll', () => {
    let clamped = clamp(0, containerBox.height, window.scrollY)
    let lerped = invlerp(0, containerBox.height, clamped)
    console.log(lerped)

    city.setAttribute('transform', `translate(0, ${lerped * 200}) matrix(1.00963,0,0,1,998.834,3465.8)`)
    water.setAttribute('transform', `translate(0, ${lerped * 200}) matrix(1.0062,0,0,1,1011.15,3463.85)`)
    bergje4.setAttribute('transform', `translate(0, ${lerped * 200}) matrix(1.93766,0,0,1.85526,494.074,2854.49)`)
    bergje3.setAttribute('transform', `translate(${lerped * 500}, ${lerped * 200}) matrix(0.965133,0,0,1,1049.98,3425.34)`)
    bergje2.setAttribute('transform', `translate(${lerped * -300}, 0) matrix(1,0,0,1,13.0848,-1194.21)`)
    grond.setAttribute('transform', `translate(0, 0) matrix(1,0,0,1,1024.99,3697.78)`)

})

