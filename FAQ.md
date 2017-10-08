
***
Spanish support

***

# sudo: sorry, you must have a tty to run sudo

Para solucionar este fallo es fácil, lo único que debera hacer es lo siguiente:

> visudo

Buscar esta linea:
***
> Defaults    requiretty

Y comentarla


