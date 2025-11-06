Welcome to the FinanceApp wiki!


<h1 data-start="146" data-end="221">💰 Proyecto: Sistema Web de Registro de Gastos Diarios (Versión Sencilla)</h1>
<hr data-start="223" data-end="226">
<h2 data-start="228" data-end="260">🧩 1. Definición del problema</h2>
<p data-start="261" data-end="540">La gente olvida dónde gasta su dinero diariamente debido a la falta de un sistema de registro accesible y rápido.<br data-start="374" data-end="377">
El objetivo es ofrecer una herramienta digital extremadamente simple que solo permita <strong data-start="463" data-end="494">registrar ingresos y gastos</strong> para mantener un <strong data-start="512" data-end="539">control de saldo básico</strong>.</p>
<hr data-start="542" data-end="545">
<h2 data-start="547" data-end="596">🎯 2. Objetivo general y objetivos específicos</h2>
<h3 data-start="598" data-end="622"><strong data-start="602" data-end="622">Objetivo General</strong></h3>
<p data-start="623" data-end="771">Desarrollar una aplicación móvil que permita a un usuario registrar sus ingresos y gastos diarios de forma instantánea y visualizar su saldo actual.</p>
<h3 data-start="773" data-end="802"><strong data-start="777" data-end="802">Objetivos Específicos</strong></h3>
<ul data-start="803" data-end="1104">
<li data-start="803" data-end="889">
<p data-start="805" data-end="889">Documentar los requerimientos y características del sistema de registro de gastos.</p>
</li>
<li data-start="890" data-end="997">
<p data-start="892" data-end="997">Diseñar e implementar una interfaz intuitiva que facilite el registro y visualización de transacciones.</p>
</li>
<li data-start="998" data-end="1104">
<p data-start="1000" data-end="1104">Probar y validar el funcionamiento del sistema para asegurar su usabilidad y correcto cálculo del saldo.</p>
</li>
</ul>
<hr data-start="1106" data-end="1109">
<h2 data-start="1111" data-end="1151">⚙️ 3. Requerimientos funcionales (10)</h2>
<ol data-start="1153" data-end="1908">
<li data-start="1153" data-end="1225">
<p data-start="1156" data-end="1225">El sistema debe permitir al usuario ingresar un monto de <strong data-start="1213" data-end="1222">gasto</strong>.</p>
</li>
<li data-start="1226" data-end="1300">
<p data-start="1229" data-end="1300">El sistema debe permitir al usuario ingresar un monto de <strong data-start="1286" data-end="1297">ingreso</strong>.</p>
</li>
<li data-start="1301" data-end="1385">
<p data-start="1304" data-end="1385">El sistema debe permitir asignar una <strong data-start="1341" data-end="1363">descripción o nota</strong> a cada transacción.</p>
</li>
<li data-start="1386" data-end="1466">
<p data-start="1389" data-end="1466">El sistema debe mostrar la <strong data-start="1416" data-end="1451">lista completa de transacciones</strong> registradas.</p>
</li>
<li data-start="1467" data-end="1539">
<p data-start="1470" data-end="1539">El sistema debe calcular y mostrar el <strong data-start="1508" data-end="1524">Saldo Actual</strong> del usuario.</p>
</li>
<li data-start="1540" data-end="1611">
<p data-start="1543" data-end="1611">El sistema debe permitir <strong data-start="1568" data-end="1580">eliminar</strong> una transacción de la lista.</p>
</li>
<li data-start="1612" data-end="1672">
<p data-start="1615" data-end="1672">El sistema debe permitir al usuario <strong data-start="1651" data-end="1669">iniciar sesión</strong>.</p>
</li>
<li data-start="1673" data-end="1732">
<p data-start="1676" data-end="1732">El sistema debe permitir al usuario <strong data-start="1712" data-end="1729">cerrar sesión</strong>.</p>
</li>
<li data-start="1733" data-end="1830">
<p data-start="1736" data-end="1830">El sistema debe <strong data-start="1752" data-end="1785">guardar los datos del usuario</strong> para que sean persistentes entre sesiones.</p>
</li>
<li data-start="1831" data-end="1908">
<p data-start="1835" data-end="1908">El sistema debe permitir <strong data-start="1860" data-end="1878">editar la nota</strong> de una transacción existente.</p>
</li>
</ol>
<hr data-start="1910" data-end="1913">
<h2 data-start="1915" data-end="1957">🧠 4. Requerimientos no funcionales (5)</h2>
<ol data-start="1959" data-end="2491">
<li data-start="1959" data-end="2064">
<p data-start="1962" data-end="2064"><strong data-start="1962" data-end="1977">Usabilidad:</strong> La entrada del monto debe ser el elemento más prominente en la pantalla de registro.</p>
</li>
<li data-start="2065" data-end="2161">
<p data-start="2068" data-end="2161"><strong data-start="2068" data-end="2084">Rendimiento:</strong> El tiempo de eliminación de una transacción no debe exceder <strong data-start="2145" data-end="2158">1 segundo</strong>.</p>
</li>
<li data-start="2162" data-end="2257">
<p data-start="2165" data-end="2257"><strong data-start="2165" data-end="2179">Seguridad:</strong> Debe requerir un mínimo de <strong data-start="2207" data-end="2223">6 caracteres</strong> para la contraseña del usuario.</p>
</li>
<li data-start="2258" data-end="2351">
<p data-start="2261" data-end="2351"><strong data-start="2261" data-end="2280">Compatibilidad:</strong> La aplicación debe ser funcional en <strong data-start="2317" data-end="2348">sistemas operativos Android</strong>.</p>
</li>
<li data-start="2352" data-end="2491">
<p data-start="2355" data-end="2491"><strong data-start="2355" data-end="2373">Accesibilidad:</strong> Los botones para agregar ingreso y gasto deben ser <strong data-start="2425" data-end="2452">distinguibles por color</strong> (verde para ingreso, rojo para gasto).</p>
</li>
</ol>
<hr data-start="2493" data-end="2496">
<h2 data-start="2498" data-end="2532">👤 5. Historias de usuario (15)</h2>
<ol data-start="2534" data-end="4337">
<li data-start="2534" data-end="2663">
<p data-start="2537" data-end="2663">Como usuario, quiero poder ver mi <strong data-start="2571" data-end="2586">Saldo Total</strong> inmediatamente al abrir la aplicación, para saber mi situación financiera.</p>
</li>
<li data-start="2664" data-end="2781">
<p data-start="2667" data-end="2781">Como usuario, quiero tener dos botones grandes ("<strong data-start="2716" data-end="2725">Gasto</strong>" e "<strong data-start="2730" data-end="2741">Ingreso</strong>"), para elegir mi acción rápidamente.</p>
</li>
<li data-start="2782" data-end="2903">
<p data-start="2785" data-end="2903">Como usuario, quiero registrar un gasto de forma tan rápida como anotar una cifra, para no interrumpir mi actividad.</p>
</li>
<li data-start="2904" data-end="3019">
<p data-start="2907" data-end="3019">Como usuario, quiero ver las transacciones <strong data-start="2950" data-end="2972">listadas por fecha</strong>, para ver el flujo cronológico de mi dinero.</p>
</li>
<li data-start="3020" data-end="3146">
<p data-start="3023" data-end="3146">Como usuario, quiero que los <strong data-start="3052" data-end="3082">gastos se muestren en rojo</strong> y los <strong data-start="3089" data-end="3110">ingresos en verde</strong>, para diferenciarlos visualmente.</p>
</li>
<li data-start="3147" data-end="3265">
<p data-start="3150" data-end="3265">Como usuario, quiero poder <strong data-start="3177" data-end="3221">deslizar una transacción para eliminarla</strong>, para remover errores de forma eficiente.</p>
</li>
<li data-start="3266" data-end="3383">
<p data-start="3269" data-end="3383">Como usuario, quiero ver un <strong data-start="3297" data-end="3342">mensaje de confirmación al iniciar sesión</strong>, para saber que el acceso fue exitoso.</p>
</li>
<li data-start="3384" data-end="3502">
<p data-start="3387" data-end="3502">Como usuario, quiero ver el <strong data-start="3415" data-end="3442">último monto registrado</strong> en la pantalla principal, para recordar mi última acción.</p>
</li>
<li data-start="3503" data-end="3614">
<p data-start="3506" data-end="3614">Como usuario, quiero poder <strong data-start="3533" data-end="3580">tocar una nota de transacción para editarla</strong>, para corregir una descripción.</p>
</li>
<li data-start="3615" data-end="3754">
<p data-start="3619" data-end="3754">Como usuario, quiero poder ver mi lista de transacciones <strong data-start="3676" data-end="3717">sin necesidad de hacer scroll lateral</strong>, para una buena experiencia móvil.</p>
</li>
<li data-start="3755" data-end="3892">
<p data-start="3759" data-end="3892">Como usuario, quiero que se me pida una <strong data-start="3799" data-end="3845">confirmación antes de eliminar un elemento</strong>, para evitar pérdidas accidentales de datos.</p>
</li>
<li data-start="3893" data-end="4005">
<p data-start="3897" data-end="4005">Como usuario, quiero tener un botón claro de "<strong data-start="3943" data-end="3960">Cerrar Sesión</strong>" en un menú, para proteger mi información.</p>
</li>
<li data-start="4006" data-end="4111">
<p data-start="4010" data-end="4111">Como usuario, quiero que el <strong data-start="4038" data-end="4076">campo de monto acepte solo números</strong>, para evitar errores de formato.</p>
</li>
<li data-start="4112" data-end="4237">
<p data-start="4116" data-end="4237">Como usuario, quiero que al agregar un gasto el <strong data-start="4164" data-end="4201">saldo se actualice inmediatamente</strong>, para tener datos en tiempo real.</p>
</li>
<li data-start="4238" data-end="4337">
<p data-start="4242" data-end="4337">Como usuario, quiero ver la <strong data-start="4270" data-end="4306">fecha en que hice la transacción</strong>, para poder hacer seguimiento.</p>
</li>
</ol>
<hr data-start="4339" data-end="4342">
<h2 data-start="4344" data-end="4401">📱 6. y 7. Mockups y Transiciones (9 Vistas Sencillas)</h2>
<p data-start="4403" data-end="4536">Estas 9 vistas se basan en el flujo esencial de la aplicación y sus estados, distribuidas entre 3 integrantes (3 vistas por persona).</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
# | Vista | Descripción y Foco del Mockup | Integrante (Ejemplo)
-- | -- | -- | --
1 | Pantalla de Login | Diseño simple con campos Email/Usuario y Contraseña, y botón "Iniciar Sesión". | Integrante 1
2 | Pantalla Principal (Estado Vacío) | Muestra solo el Saldo Actual ($0.00) y los dos botones principales ("Gasto" / "Ingreso") en la parte inferior. | Integrante 1
3 | Pantalla Principal (Lista con Datos) | Muestra el Saldo Actual y la lista de transacciones. Gastos en rojo, Ingresos en verde. | Integrante 1
4 | Modal/Formulario para REGISTRAR Gasto | Formulario emergente para ingresar el Monto y la Nota/Descripción. (Debe tener campo para la fecha, por defecto la de hoy). | Integrante 2
5 | Modal/Formulario para REGISTRAR Ingreso | Similar al gasto, pero con foco en el color verde, para ingresar Monto y Nota/Fuente. | Integrante 2
6 | Modal de Confirmación de Eliminación | Muestra la alerta: “¿Desea eliminar esta transacción de $[Monto] con nota '[Nota]'? Sí / No”. | Integrante 2
7 | Pantalla de Registro de Usuario | Formulario para crear una nueva cuenta (Usuario, Contraseña, Confirmar Contraseña). | Integrante 3
8 | Modal/Formulario para Editar Transacción | Formulario para modificar la Nota y el Monto de un registro existente. | Integrante 3
9 | Vista de Menú Lateral/Configuración | Menú simple (oculto en el lateral) con opciones: "Cerrar Sesión" y "Ayuda (Acerca de)". | Integran

</div></div>