# Connexions de xarxa amb Virtualbox

A continuació procedirem a explicar mitjantçant la pràctica i pas a pas les diferents formes de configurar la xarxa de les màquines virtuals en el programa VirtualBox. Com s'ha dit [en un altre document](index.html), en estes pràctiques emprarem dos máquines virtuals, anemanades *Client 1* i *Client 2*, i la màquina amfitriona, amb sistema operatiu Windows.

## 1. *Host-only*

En primer lloc hem d'acudir a la configuració de la màquina virtual *Client 1* i en la pestanya de xarxa, seleccionar **"Adaptador solo-anfitrión"**, i en *"Avanzadas"* seleccionar l'opció **"Permitir todo"** en *Modo promíscuo* perquè capture els paquets que passen per la xarxa, ja que si no se selecciona esta opció no es comunicaran.

![Opció *"Adaptador solo-anfitrión"* y mode promiscu](imgs/vb_host_only.png)

Desactivarem el firewall de l'equip amfitrió:
- escrivim en el buscador *"firewall de Windows"* i entrem.
- seleccionem *"Activar o desactivar Firewall de Windows"* i desactivem ambdós.

![Desactivar Firewall de Windows](imgs/vb_desactivar_fw.png)

Ara canviem l'adreça IP de la màquina virtual i de l'equip amfitrió:
- per a canviar l'adreça IP de l'amfitrió, anirem al *Panel de control > Redes e Internet > Centro de redes y recursos compartidos* i seleccionarem *Propiedades* del menú contextual de l'adaptador *VirtualBox Host-Only Network*. Ahi farem doble clic sobre *Protocolo de Internet versión 4 (TCP/IPv4)* i indicarem l'adreça i la màscara de subxarxa.

![Canviar la IP del host](imgs/vb_host_only_adaptador_host.png)

- per a canviar la IP de la màquina virtual, ho farem mitjantçant la línia de comandaments, modificant l'arxiu **interfaces** i reiniciant el servei de xarxa.
    - en primer lloc, introduïrem el comandament `nano /etc/network/interfaces` i canviarem la línia  
    ```bash
    auto eth0
    iface eth0 inet dhcp
    ```

    per aquesta altra (indicant els paràmetres que desitgem):

    ```bash
    auto eth0
    iface eth0 inet static
    address (ADREÇA_IP)
    netmask (MASCARA_DE_XARXA)
    ```
    - per a guardar i sortir: `Ctrl+O` i acceptar, i `Ctrl+X`.

    ![Canvi IP d'un equip Linux](imgs/vb_ip_linux.png)

    - ara només cal reiniciar el servei de xarxa perquè els canvis tinguen efecte. Per a d'això, indicarem el següent comandament:
    ```bash
    /etc/init.d/networking restart
    ```

Després d'açò, ja podem verificar la connexió entre la màquina virtual i l'amfitriona utilitzant el comandament *ping* i la IP de la màquina amb la qual ens volem connectar.

![Comprovació de connectivitat entre amfitrió i MV](imgs/vb_ping_comprovacio.png)

## *Bridge*

Primerament hem d'anar a la configuració de la màquina virtual *Client 1* i en la pestanya de **xarxa** seleccionar ***"Adaptador puente"***, i en **avanzadas**, seleccionar l'opció ***"Permitir todo"*** en la part de **modo promiscuo**.

![Configuració adaptador pont en VirtualBox](imgs/vb_bridge.png)

Quan seleccionem ***"Adaptador puente"***, ens permet canviar l'opció *Nombre*, on podem seleccionar una de les targetes de xarxa que tinguem connectades, en el cas que en tinguem vàries. Gràcies a aquesta opció, la màquina virtual es connectarà a la xarxa on estiga eixa targeta.

![Exemple selecció d'una targeta de xarxa o altra](imgs/vb_seleccio_targeta_xarxa.png)

Posteriorment, podem configurar els adaptadors de l'equip amfitrió i de la màquina virtual perquè accepten les adreces IP d'un servidor DHCP (ja hem vist com es fa en apartats anteriors).

Només ens restaria comprovar que les dos màquines (amfitrió i virtual) estan en la mateixa xarxa.

![Configuracions de xarxa d'amfitrió i MV](imgs/vb_brige_config_xarxa.png)