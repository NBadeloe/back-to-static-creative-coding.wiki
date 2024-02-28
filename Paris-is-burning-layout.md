# Analyseren
Ik heb een prompt gekregen voor dit project door gebruik te maken van een randomiser.

![WhatsApp Image 2023-11-01 at 1 00 33 PM](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/15dc9231-3c44-459a-ae94-633aa7d43074)

Ik ben op basis van deze prompt op pinterest gaan onderzoek wat destabilizing complex composition layout.

![WhatsApp Image 2023-11-01 at 2 12 33 PM](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/0a73e250-22fc-4a23-bc60-5ec3e9dd49fd)

Op basis van de inspitatie die ik op pinterest heb gevonden heb ik we voor gekozen om paris is buring te gebruiken als destabilizing aspect. Dit omdat de documentaire gaar over het leven van belangrijke queer iconen in de jaren 80 binnen de black vogueing scene. Waar zij voor staan en de activisme binnen hun vak staat voor mij als het destabiliseren. Deze documetaire gaf mij persoonlijk een beter beeld van de manier waarop mensen keken naar queer mensen in de janren 80, vooral door de aids epidemie die veel impact had op deze groep. Zij creëerden een veilig omgeving voor de mensen die door de maatschapij opzij werden gezet. 

# Ontwerpen

Ik ben begonnen door te schetsen. 

![WhatsApp Image 2023-11-01 at 1 19 14 PM (1)](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/3702624d-9c52-4d5e-9180-ac71f14a0694)
![WhatsApp Image 2023-11-01 at 1 19 14 PM](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/3a970f75-4185-4e43-8b1e-c172ac95a33f)
![WhatsApp Image 2023-11-01 at 1 19 15 PM](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/1dea45b4-0285-40b3-a7c0-8c65e3ede90f)


# Bouwen
Ik heb gebruik gemaak van sveltekit en gsap om de website te bouwen.

## Gsap
Het GreenSock Animation Platform (GSAP) is een populaire set van JavaScript tools voor het bouwen van animaties op het web. Hiermee kan je makkelijker animaties maken zolang er javascript toe gepast kan worden op je elementen. 

### Importeren packages

    `import { gsap } from "gsap";`
    `import { ScrollTrigger } from "../../../node_modules/gsap/ScrollTrigger";`
    `import { MotionPathPlugin} from "../../../node_modules/gsap/MotionPathPlugin"`
    `import { onMount } from "svelte";`
    `gsap.registerPlugin(ScrollTrigger);`
    `gsap.registerPlugin(MotionPathPlugin); `

### Code
`onMount(() => {`
    `gsap.to(".header-img", {`

			`xPercent: -40,`
			`ease: "none",`
          
			`scrollTrigger: {`
				`trigger: ".header-img",`
				`start: "top 50%",`
				`end: "bottom top",`
				`scrub: true,`
                `motionPath : {`
                    `path : [{ x: 800, y: 200 },`
                            `{ x: 900, y: 20 },`
                            `{ x: 1100, y: 100 },]`
                `},`
                `markers : false`
            `}`
 
    `});`
`})`
***



# Integreren
Tijdens het live zetten van mijn project liep ik tegen een error op. 
![image](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/42c7cb81-4a67-4c9d-b36c-31a5636566e3)

Om heel eerlijk te zijn begreep ik niet wat er mis was maar ik kon er wel vaag uit halen dat er iets mis was met een van de benodigde packages. Ik heb daarom om zeker te zijn documentatie gezocht voor het intergreren van vercel met svelte. Hieruit bleek dat ik de vercel adapter package niet had geinstaleerd:

[BUILD AND DEPLOY  Vercel](https://kit.svelte.dev/docs/adapter-vercel)

Nadat ik de package had geinstaleerd kon ik eindelijk mijn project live zetten
![image](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/6f7ddeec-e01d-482f-b43c-12b19984e8f2)



# Testen

## Lighthouse test
![image](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/c9cb255c-ad8e-4b52-a429-44a67f4f9c52)

### Performance
![image_2023-11-01_133741780](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/6e1af4f7-66ea-45fc-a255-b8e880cad49f)

### Accesibility
![image](https://github.com/NBadeloe/back-to-static-creative-coding/assets/48018083/50801bde-ef17-4532-a842-c0000a7a10d2)



