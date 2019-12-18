GROUP CHAT :)

REP1:

- napravljen server i klijent, klijent tek u pocetnoj fazi(za sada sluzi za proveru komunikacije izmedju servera->klijenta)
- koriscene biblioteke QTcpServer QTcpSocket...
- povezani server i klijent,povezivanje ostvareno preko socketa, koriscenjem signal-a i slot-ova
- povezivanjem na server klijent se javlja svim ostalim klijentima da je povezan(server->broadcastAll)
- kada se diskonektuje, takodje server obavestava sve klijente da je trenutni diskonektovan
- za sada nema gui-a sve radi u terminalu



SERVER POKRENUT:

![slika1](https://github.com/MATF-RS20/RS023-group-chat/blob/master/images/1.png)

PRVOM KLIJENTU STIZE PORUKA DA SU OSTALA 2 POVEZANA PORUKOM "CAO SIMA!":
![slika2](https://github.com/MATF-RS20/RS023-group-chat/blob/master/images/2.png)

PRIKAZ TERMINALA NA SERVERSKOJ STRANI(ready read poruka predstavlja to da je server uhvatio signal klijenta za pisanje):
![slika3](https://github.com/MATF-RS20/RS023-group-chat/blob/master/images/3.png)

PRVI KLIJENT OBAVESTEN DA SU OSTALA 2 DISKONEKTOVANA:
![slika4](https://github.com/MATF-RS20/RS023-group-chat/blob/master/images/4.png)

TERMINAL NA SERVERU KADA SE KLIJENT DISKONEKTUJE:
![slika5](https://github.com/MATF-RS20/RS023-group-chat/blob/master/images/5.png)


PLAN ZA REP2:
- omoguciti neku vrstu logovanja na server koriscenjem gui-a na strani klijenta...(mozda nickname,password,host,port)
- pravljenje gui-a za chat na strani klijenta(text-box gde moze da pise, dugmici za slanje,text-box gde mu stizu poruke u groupChat-u...)