El proceso de vulneración se documentó en el siguiente proceso:

1. Descarga de herramientas:

Verificamos con ‘pyhton --version’ que Python (código en el que se encuentra construido sqlmap) esté instalado en la computadora.
De acuerdo con la sugerencia del profesor, se usó la herramienta sqlmap, descagánola en la computadora usando comandos, la siguiente imagen muestra la ejecución del comando en CMD y el resultado de la instalación y actualización de sqlmap.

!(instalacion_sqlmap)[../evidencias/1.png]

Se realizó la descarga de wafw00f para identificar que WAF protege la página objetivo

!(instalacion_wafw00f)[../evidencias/2.png]

Se realizó la descarga de go y se comprobó en CMD, esto como paso previo a la instalación de Nuclei ejecutando comando en CMD

!(instalacion_nuclei)[../evidencias/3.png]

2. Búsqueda de página web

Buscamos páginas web en las que explícitamente se enviaran datos a través de un formulario, de forma similar a la página web creada para la presentación de las práctica 6, 7 y 8, con el fin de facilitar hacer una inyección sql. La página seleccionada fue justamente la página que permite acceder a información académica de los estudiantes de la universidad del Claustro de Sor Juana validando usuario y contraseña. El link de la página es el siguiente:

https://saecescijuc.com/saev3/

Escaneamos la página usando las tres herramientas antes mencionadas para conocer el nivel de seguridad de la página, primero probamos con sqlmap y verificar rápidamente si existían campos inyectables en el formulario. Usamos el comando:

sqlmap -u "https://saecescijuc.com/saev3/" --batch --forms --crawl=2

Este comando realiza lo siguiente:
• --batch: Este fragmento le indica a sqlmap que en vez de detenerse en cada pregunta del formulario para confirmar cada acción, se responde automáticamente (se observa en fragmentos donde existen [Y/N/C] opciones para continuar con la auditoría).
• --forms: Busca, analiza y prueba los campos de formularios HTML (como logins, búsquedas o registros) como posibles puntos de inyección.
• --crawl=2: Rastrea enlaces desde la URL objetivo hasta una profundidad de 2 para descubrir nuevas rutas y formularios.

Con el comando anterior pudimos realizar búsquedas más profundas en la seguridad y filtros de la página, los resultados arrojaron que ningún parámetro parece ser inyectable. En la siguiente imagen se muestra solo un fragmento del resultado, pues es un texto largo.

!(sqlmap)[../evidencias/4.png]

En los resultados no se encontró ninguna vulnerabilidad muy evidente ni parámetros no inyectables, usamos wafw00f para saber si es que esta página estaba protegida por un WAF que impidiera el paso de SQLi desde sqlamp, usamos el comando:

wafw00f -a -v https://saecescijuc.com/saev3/login

Este comando realiza lo siguiente:
-a Busca todos los WAF que podrían estar protegiendo una página web en lugar de detenerse en el primero que encuentra.
-v Nos da información detallada de los resultados, incluso es posible usar -vvv para obtener mejores reportes, para este caso solo se usó el primer nivel.

El uso del anterior comando nos reveló que según wafw00f, la página parecía no estar protegida por un WAF, lo que no quiere decir que no exista uno en modo "stealth" o que automáticamente sea vulnerable por este simple hecho, por lo que continuamos la auditoría usando Nuclei; el resultado del análisis con wafw00f se muestra en la siguiente imagen adjunta.

!(wafw00f)[../evidencias/5.png]

Después de concluir la prueba con wafw00ll, probamos la seguridad con Nuclei usando el siguiente comando:

nuclei -u https://saecescijuc.com/saev3/ -rl 20 -o salida.txt

!(Nuclei)[../evidencias/6.png]
