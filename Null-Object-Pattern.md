# Null object pattern
![pattern](https://bgasparotto.com/wp-content/uploads/2017/04/design-pattern-null-object-logo.png)

**We should use the Null Object Pattern when a  _Client_  would otherwise check for  _null_ just to skip execution or perform a default action.** In such cases, we may encapsulate the neutral logic within a null object and return that to the client instead of the _null_ value. This way client's code no longer needs to be aware if a given instance is _null_ or not.

Dovremmo utilizzare il pattern **Null Object** quando un **client** altrimenti effettuerebbe un controllo per **null** solo per saltare l'esecuzione o effettuare un'azione di **default**

In questi casi, potremmo **incapsulare** una logica neutrale in un **oggetto null** e ritornarlo al client invece del **valore nullo**, in questo modo il client non ha più bisogno di sapere se una data istanza sia **null** oppure no.