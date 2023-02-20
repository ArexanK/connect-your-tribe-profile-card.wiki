# Analyseren 
Voor deze opdracht heb ik opnieuw een profile card gemaakt maar dit keer met Node.js. IK heb eerst mijn gegevens in whois.fdnd.nl ingevuld (json file) en dit vervolgens opgehaald en gekoppeld aan de profile card. Vervolgens heb ik profile card live gezet op cyclic en link geplaatst op Github. 

<img width="1256" alt="7C1332D0-6B9B-49E0-92A3-F705AA2A5347" src="https://user-images.githubusercontent.com/94745953/218072427-4c959419-3fda-4059-baab-43d4f14525dc.png">


# Ontwerpen

Voor deze opdracht heb ik twee sketches, ik heb een test versie en een original versie die ik nog moet make. 


![84C29B51-9657-492A-8989-13C40215ADD7](https://user-images.githubusercontent.com/94745953/218070374-3baf52fd-0a2b-4edd-948b-efddf7c559a4.jpeg)


# Bouwen

const url staat vastgelegd doordat ik json file heb ingevuld met mijn gegevens.
Vervolgens ga informatie fetchen dat opgeslagen is in de URL, dit doe ik met await fetch. Door await fetch te gebruiken wachten we tot info van json file wordt opgehaald. 

Als gegevens is opgehaald wordt index data gerenderd. 


```
const url = 'https://whois.fdnd.nl/api/v1/member/arexan-kheyrdoon' // url in const: 
const data = await fetch(url).then((response) => response.json()) // await fetch: wachten tot info van json file wordt gehaald
//response.json: response is in json file geplaatst

// Maak een route voor de index
app.get('/', function (req, res) { // get= een bezoeker 
  // res.send('Hello World!') 
  res.render('index', data) // render= genereren van een pagina
})

```

![172C23CA-F7E4-435C-BD72-641AE2B6107C](https://user-images.githubusercontent.com/94745953/218070697-027590bb-21d7-42e8-a290-3f8278f34824.jpeg)

![4AB3A0EF-4E95-4EC5-9EA2-5868FB886F99](https://user-images.githubusercontent.com/94745953/220054417-80755c89-6b9e-498a-8da0-6fb2b7d94a65.jpeg)



# Integreren
IK heb website gepubliceerd van Cyclic en link opgeslagen in GitHub pages. 
<img width="1346" alt="2DDFB726-2437-4A39-8F37-DFDE21A79272" src="https://user-images.githubusercontent.com/94745953/218073460-9efde1d9-939c-46a2-9bf8-527da3b9368d.png">



# Testen

Met twee medestudenten getest en naar mijn code gekeken. Issues zijn ingeschoten, dit heb ik verwerkt en afgesloten. 
https://github.com/ArexanK/connect-your-tribe-profile-card/issues
