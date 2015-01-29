### Test Case: Saman aikaisen käytön testaus  
Test Case Id: 01  
Owned: Taniz  
Date: 22.1.2015  

### Tausta info
Alusta: Windows 7 Professional, Service Pack 1  
Firefox 35.0  
Chrome Version 39.0.2171.99 m (64-bit)  
Tunnus: testi9000@hotmail.com  
Pass: testi9000  


### Testi ohjeet

1. Aukaise Firefox ja kirjaudu sisään contriboardiin yllä olevilla tunnuksilla [Contriboard](http://contriboard.n4sjamk.org/login)
2. Luo boardi nimellä testi
3. Luo ticketti nimellä derp
4. Aukaise ticketti ja editoi tietoa, pidä editointi auki
5. Aukaise chrome ja kirjaudu samoilla tunnuksilla sisään
6. Yritä poistaa editoinnissa olevaa tickettiä

Jos ticketin poistaminen estettiin, PASS  
Jos ticketti pystyttiin poistaa, FAIL  


---------------------------------------

### Test Case Name:Test Case 2  
Test Case Id: 02  
Owned: Taniz  
Date: 29.1.2015  


### Testing tools
Alusta: Windows 7 Professional, Service Pack 1  
Firefox 35.0  


### Testi ohjeet

1. Mene Contriboardin sivuille [Contriboard](http://contriboard.n4sjamk.org/login)  
2. Paina register  
3. Yritä luoda käyttäjä testi1@hotmail.com salasana testi1  

Jos vastaukseksi ei tule validate fail, niin testi on PASS   
Jos vastaukseksi tulee validate fail, niin testi on FAIL    



---------------------------------------

### Test Case: Boardin luominen  
Test Case Id: 03  
Owned: Taniz  
Date: 29.1.2015 


 ### Tausta infoa    
Alusta: Windows 7 Professional, Service Pack 1  
Firefox 35.0   
Tunnus: testi9000@hotmail.com  
Pass: testi9000  


### Testi ohjeet  

1. Aukaise Firefox ja kirjaudu sisään contriboardiin yllä olevilla tunnuksilla [Contriboard](http://contriboard.n4sjamk.org/login)
2. Aukaise uusi tabi Firefoxissa, navigoi sivulle [Sivu](https://en.wikipedia.org/wiki/Lanny_McDonald)
3. Paina johonkin kohtaan Wikipedia artikkelia ja paina CTRL + A, paina sen jälkeen CTRL + C
4. Mene takaisin Contriboardiin ja paina Create board.
5. Boardin nimen luonnissa painat CTRL + V jolloin kaikki aikaisemmin kopioitu teksti tulee boardin nimeksi.


Jos Boardin luominen onnistuu, testi on PASS.   
Jos Boardin luominen epäonnistuu, testi on FAIL.   


---------------------------------------

### Test Case: Boardin ticketin luominen     
Test Case Id: 04   
Owned: Taniz  
Date: 29.1.2015 


 ### Tausta infoa    
Alusta: Windows 7 Professional, Service Pack 1  
Firefox 35.0   
Tunnus: testi9000@hotmail.com  
Pass: testi9000 


### Testin suoritus   

1. Aukaise Firefox ja kirjaudu sisään contriboardiin yllä olevilla tunnuksilla [Contriboard](http://contriboard.n4sjamk.org/login)
2. Aukaise uusi tabi Firefoxissa ja mene sivulle [Sivu](http://www.degraeve.com/reference/specialcharacters.php)
3. Paina hiirellä johonkin sivulle (ei hyperlinkkiin), paina CTRL + A, paina CTRl + C
4. Mene takaisin Contriboardiin.
5. Luo uusi Boardi nimellä testi
6. Luo uusi ticketti jonka nimeksi laitat juuri kopioimasi teksti, eli paina hiirellä nimeämis kenttään ja paina CTRl + V


Jos ticketin luonti onnistuu, testi on PASS   
Jos ticketin luonti epäonnistuu, testi on FAIL   