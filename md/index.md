# Tipus de connexions de xarxa en programari de virtualització

## 1. Tipus de connexions de xarxa

Els programaris de virtualització són programes que s'utilitzen per a crear i treballar amb màquines virtuals, que és una simulació d'un ordinador i que pot executar qualsevol programa utilitzant els recursos del propi ordinador físic.

Estos programes són utilitzats tant pels usuaris com per empreses. Els usuaris els utilitzen per a realitzar pràctiques sense necessitat de comprar un ordinador físic pel cost que això comporta o per a provar programes i configuracions, ja que el que passe en la màquina virtual no afecta al funcionament de l'equip amfitrió. D'esta forma, si passa alguna cosa en la màquina virtual, només cal eliminar eixa màquina i crear-ne una altra. Per la seua banda, les empreses les utilitzen per a crear els seus servidors DHCP, els servidors web o qualsevol altres.

En els propers punts mostrarem i explicarem les diferents formes en què podem configurar la xarxa en una màquina virtual, ja que en funció de com es connecten, s'empraran d'una manera o altra, i per a d'això utilitzarem dos dels programes més comuns: ***Oracle VirtualBox i VMware***.

Començarem amb una breu explicació dels diferents tipus de connexions de xarxa.

## Mode *Bridge*

*Bridge* és la forma més fàcil d'atorgar accés a la xarxa a una màquina virtual. Per això en ocasions serà la connexió per defecte en crear una màquina virtual.

Quan està en *mode bridge*, la teua xarxa local s'estén fins a la teua màquina virtual. Encara que el teu equip es connecte a la xarxa mitjantçant el maquinari del teu ordinador físic, **la màquina virtual serà totalment independent de la xarxa**. D'esta manera, una màquinua virtual pot utilitzar tots els serveis disponibles en la xarxa on està connectada, incloent els servidors d'arxius, les impresores i les portes d'enllaç. De la mateixa manera, tota PC o màquina virtual que estiga connectada de la mateixa manera, podrà emprar els recursos de la màquina virtual com si fóra un equip físic en la mateixa xarxa.

D'esta forma, si el teu equip físic està configurat per a rebre una adreça IP per un servidor DHCP, la teua màquina virtual rebrà una IP del mateix servidor DHCP.

![Esquema de connexió d'una màquina virtual en mode Bridge](imgs/mode_bridge.png)

### Mode *host-only*

Com el seu nom indica, *host only* només connecta la màquina virtual amb el seu amfitrió (l'ordinador físic).

Quan està en mode *host-only*, la màaquina virtual està totalment aïllada de la xarxa d'àrea local, ja que la xarxa de la **màquina virtual està dins del propi equip i és invisible i inaccessible per qualsevol altre equip de la xarxa**.

![Esquema de connexió d'una màquina virtual en mode Host-only](imgs/mode_host_only.png)

## Mode *NAT*

*NAT* (Network Address Translation) va ser pensat per a solventar el problema de la mancança d'adreces IP, de forma que xarxes d'ordinadors utilitzen un rang d'adreces especials (IP privades) i es connecten a internet utilitzant una única adreça IP (IP pública), d'esta forma vàries PCs es connecten a internet amb una única IP.

En les màquines virtuals el que passa és que la MV rebrà una IP d'un servidor DHCP virtual. Tanmateix, qui demana la IP serà el firewall dins l'aplicació de virtualització, que substitueix a la teua màquina virtual. Així, qui s'encarrega de comunicar-se amb la xarxa fora del teu equip serà el teu firewall, no la teua màquina virtual.

![Esquema de connexió d'una màquina virtual en mode NAT](imgs/mode_NAT.png)

## Mode *xarxa interna*

*Xarxa interna* és una manera de connectar vàries màquines virtuals entre elles creant una xarxa privada. D'esta forma, les màquines virtuals no podran veure l'amfitrió ni al revés.

Amb esta opció podem crear més d'una xarxa interna de forma senzilla, i també podem treballar amb vàries xarxes internes de forma molt simple.

![Esquema de connexió d'una màquina virtual en mode xarxa interna](imgs/mode_xarxa_interna.png)

## No connectat

Aquesta opció indica que hi ha una targeta de xarxa instal·lada però no està connectada a cap altre lloc. Aqeusta configuració s'utilitza perquè no es perda la configuració, ja que encara que estiga en mode *no connectat*, la targeta de xarxa guarda la configuració especificada.

> Després d'explicar les opcions, anem a dur-ho a la pràctica. Per a fer-ho, utilitzarem dos màquines virtuals amb un sistema operatiu Ubuntu (*Client 1* i *Client 2*) i un ordinador amfitrió amb un sistema operatiu Windows.
> ![Esquema de l'objectiu de la pràctica](imgs/objectiu_practica.png)

