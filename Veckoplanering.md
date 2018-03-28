### Övergripande
- [x] Lär dig hantera Firebase.
- [x] Lär dig implementera Firebase i din app.
- [x] Kom underfund med vilka klasser som potentiellt kan bli nödvändiga.
- [x] Kom underfund med hur en rimlig kategorisering av klasserna kan se ut (mapp-system).
- [x] Kom upp med en rimlig start-design. Enkel och smidig (undvik scope creep till varje pris).
- [ ] Komma upp med en första prototyp redo för testning. 
- [ ] Se till att designen följer Android Development Guidelines.
- [ ] Se till att applikationen faktiskt blir det som från början var tänkt. 


***


### Vecka 11 : Firebase Hantering (*success*)
- [x] Wireframe/Mockup hur min app kommer fungera/se ut.
- [x] Skapa ett konto på firebase.google. Koppla detta konto till ditt nuvarande projekt (PetShare). Gå efter din YT-tutorial här. 
- [x] Gå igenom YT-tutorial för syntax/hantering av Firebase.
- [x] Implementera Firebase i en separat app (för träning). 


***


### Vecka 12 : Mer av Firebase (*success*)

- [x] Fortsätt gå igenom YT-tutorials för Firebase-hantering. (Försök hinna med hela nästa del denna vecka).
- [x] Försök skapa en egen app som använder sig av Firebase, främst för "Create New Account" funktioner.
- [x] Få förståelse för hur du kan därefter implementera denna funktionalitet i din egen app, tillsammans med "widgets" och "views". 

Kommentarer:

Det har varit en intensiv vecka med att försöka förstå Firebase. Kopplingen mellan ens applikation och Firebase var något enklare än att faktiskt lägga till funktioner såsom att logga in, logga ut etc. Uppenbarligen så är det främst tre viktiga instanser som samarbetar med varandra:
- FirebaseAuth
  - Ansvarar för själva autentiseringen, där viktiga metoder ingår såsom signInWithEmailAndPassword() samt signOut(). 
- FirebaseAuth.StateListener
  - Implementerar ett viktigt interface som hjälper programmeraren att förstå om en användare är inloggad eller inte. Det är även här man hämtar användardata med hjälp av getCurrentUser() metoden. 
- FirebaseUser
  - Själva användaren av Firebase, dvs den som loggar in/loggar ut. 

Jag känner mig mera hemma i språket just nu och kommer att påbörja min riktigt app denna vecka. 

***


### Vecka 13 : Påbörjar PetShare appen

- [ ] Påbörja PetShare appen med Firebase implementerat. 
- [ ] Försöka komma upp med en rimlig start-design för inloggningsskärmen.
- [ ] Användaren kan logga in på min app.
- [ ] Användaren kan logga ut från min app.
- [ ] Försöka komma upp med en rimlig start-design för "nyhetsflödet".

***


### Vecka 14 : 


***


### Vecka 15 :


***


### Vecka 16 :