# Defensa · Variante 2

## Paso 1 · La avería
- Pruebas que se pusieron en rojo: de la parte a, a3 y a3b, en la parte be no me sale nada mal.

- Qué miré para encontrarla (orden y lo que vi): me meti al archivo de nftables y vi una linea que no deberia estar ahi: "iifname "lan" oifname "dmz" drop".

- Qué estaba mal y por qué rompía esas pruebas: la regla tumba las conexiones de lan a dmz y las oficionas estan en la lan y la tienda en la dmz, el apartado a3 es habilitar esa conexión.

- Cómo lo arreglé: comentando la linea se arregla, la comento y no la borro como prueba de que ese fue el error, tambien se podria borrar y seria igual de efectivo.

## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala): la original era:
"iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport 22 accept comment "COMERCIAL -> TIENDA a traves de VPN -> DMZ""
como queda tras el cambio:
"iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport { 443 , 22 } accept comment "COMERCIAL -> TIENDA a traves de VPN -> DMZ en defensa""

- En qué tabla y cadena, y por qué ahí: dentro de la tabla chain forward ya que es un redireccionamiento y ahi ya que ya hay una regla para permitir el acceso, por lo tanto es mejor simplemente especificar otro puerto adicional a la regla ya estipulada.

- Lo que sale en la comprobación: antes de aplicar los cambios no sale nada, se corta, despues:
root@comercial:/# curl -s --max-time 3 http://172.16.20.10:443
Tienda online de Bodegas Atlantico · producto 

- Pruebas del comprobador que cambian, y por qué: en el comprobador salen como correctas tras los cambios por un motivo, en ningun lado comprueba que en la linea B3 solo este el puerto 22, comprueba que este ese puerto.