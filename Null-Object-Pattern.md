# Null object pattern
![pattern](https://bgasparotto.com/wp-content/uploads/2017/04/design-pattern-null-object-logo.png)

Dovremmo utilizzare il pattern **Null Object** quando un **client** altrimenti effettuerebbe un controllo per **null** solo per saltare l'esecuzione o effettuare un'azione di **default**

In questi casi, potremmo **incapsulare** una logica neutrale in un **oggetto null** e ritornarlo al client invece del **valore nullo**, in questo modo il client non ha più bisogno di sapere se una data istanza sia **null** oppure no.