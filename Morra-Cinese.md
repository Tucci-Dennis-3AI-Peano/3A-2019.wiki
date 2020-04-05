<html>
<body>
<h1 id="titolo" >Benvenuto</h1>
<h2 id="informazioni">Fai la tua scelta</h2>
<h3 id="carta"	  
onclick="cliccatoCarta()">-CARTA</h3>
<h3 id="forbici"
onclick="cliccatoForbici()">-FORBICI</h3>
<h3 id="sasso"
onclick="cliccatoSasso()">-SASSO</h3>
<button id="pulsante"
onclick="verdetto()">Conferma</button>
<script src=giuoco.js/></script>
</body>
</html>

### E' stato eseguito un file HTML ed è stato, poi, completato con un file JavaScript (chiamato giuoco.js), mostrato qui di seguito:

alert("Sono Javascript e sono pronto a servirti ;)");

var nomeGiocatore = window.promt("Ciao, inserisci il tuo nome: ");

document.getElementByld("titolo").innerHTML="Benvento " + nomeGiocatore;

var sceltaUtente;

function cliccatoCarta() {
 sceltaUtente= "carta";
 alert(nomeGiocatore + "hai scelto " + sceltaUtente);
}

function cliccatoForbici() {
 sceltaUtente= "forbici";
 alert(nomeGiocatore + "hai scelto " + sceltaUtente);
}

function cliccatoSasso() {
 sceltaUtente= "sasso";
 alert(nomeGiocatore + "hai scelto " + sceltaUtente);
}

function verdetto() {
 
document.getElementByld("carta").style.display='none';

document.getElementByld("forbici").style.display='none';

document.getElementByld("sasso").style.display='none';

document.getElementByld("pulsante").style.display='none';
 var sceltaComputer;
 if(sceltaUtente == "carta"){
  sceltaComputer = "forbici";
}
 if(sceltaUtente == "forbici"){
  sceltaComputer = "sasso";
}
 if(sceltaUtente == "sasso"){
  sceltaComputer = "carta";
}
document.getElementByld("titolo").innerHTML = nomeGiocatore + "HAI PERSO MUHAUHAUHA";
document.getElementByld("informazioni").innerHTML = "Il computer ha scelto" + sceltaComputer +". Tu, stupido, hai scelto " + sceltaUtente;
}

