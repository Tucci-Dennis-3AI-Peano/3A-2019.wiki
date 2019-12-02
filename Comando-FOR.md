# Il comando For
Questo comando si usa creando un file e modificarlo con i comandi
**for [nome da scegliere] in [parole a scelta],**
**do,**
**echo [nome specificato],**
**done,**

Per scrivere più parole nello stesso file, bisogna usare le virgolette.
Dopo averlo salvato basta fare il comando **Source [nome del file]**
Così facendo si ottengono le parole scelte.

## Esempio
nano ciao.sh,
for nome in "Mario Verdi" "Giorgio Rossi" "Gianni Bianchi",
do,
echo $nome,
done,
(salva),
source ciao.sh,
(risultato),
Mario Verdi,
Giorgio Rossi,
Gianni Bianchi,