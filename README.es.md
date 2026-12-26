# Registro de vigilancia de sitios

**Un registro de vigilancia de sitios web para equipos pequeños, local ante todo, sin cuenta y sin suscripción: informes escritos en español, inglés y francés, interfaz en 76 idiomas. Registramos cada revisión a mano, y el registro guarda la prueba con fecha.**

**Herramienta en línea:** https://oviainc.github.io/site-watch-ledger/

![Flujo de trabajo: registrar una revisión, registro de prueba con fechas, informe semanal](assets/workflow.svg)

![Vista previa de la herramienta: panel con una cifra de días para el vencimiento del certificado y líneas de registro](assets/preview.svg)

## Lo que construimos

Construimos este registro para un trabajo sencillo que sigue importando cada semana: saber qué sitios se revisaron, cuándo ocurrió cada revisión, qué encontró la revisión y qué certificado está a punto de vencer. La memoria y las notas sueltas no pueden responder esas preguntas después. Un registro con fechas sí puede.

Dicho con claridad: la versión 1 es un registro manual. La herramienta no recupera nada, no prueba nada y no vigila nada por sí sola. Visitamos cada sitio, registramos lo que encontramos, y el registro mantiene todo en orden.

Con esta herramienta, nosotros:

- Abrir con una **empresa ficticia de demostración**, Verano Studio, cuyos tres sitios de demostración llevan revisiones ya registradas en inglés, francés y español bajo un aviso claramente indicado, para que el registro de prueba con fechas, la cuenta atrás de los certificados y el informe semanal ya tengan con qué trabajar; un clic borra la demostración para siempre y empieza de vacío
- Añadimos un **sitio** una vez, con un nombre, una dirección y una **fecha de vencimiento del certificado** tomada del propio certificado
- Nombramos un **responsable de la renovación** para cada sitio, la persona que renueva su certificado: el nombre figura en la tabla de sitios junto a la fecha de vencimiento, se define o se borra desde la lista en cualquier momento, se cuenta en el panel, se reparte en una vista **Por responsable de la renovación**, y pasa al informe semanal, que también nombra los sitios sin responsable en el registro, para que un certificado que vence apunte siempre a una persona, nunca solo a una fecha
- Leemos la vigilancia **por última revisión**: cada sitio agrupado según su última revisión, revisado en los últimos 7 días, última revisión hace 8 a 30 días, o hace más de 30 días o nunca revisado, con un número y una parte para cada grupo, para que un sitio que sale del ritmo semanal sea un número de un vistazo, no un hueco descubierto después
- Leemos la vigilancia **por vencimiento del certificado**: cada sitio agrupado según la fecha de vencimiento en su registro, vencido, vencimiento en 30 días, vencimiento en más de 30 días, o sin fecha de vencimiento fijada, con un número y una parte para cada grupo, para que la ventana de renovación sea una imagen de todo el registro, no una señal leída sitio por sitio
- Leemos la vigilancia **por último estado**: cada sitio agrupado según el estado de su revisión más reciente, en línea, caído, cambiado o problema, o sin revisión aún, con un número y una parte para cada grupo, para que los sitios que piden atención primero sean una imagen de todo el registro, no un barrido de la tabla
- Leemos la vigilancia **por sitio**: cada sitio con las revisiones registradas para él, su parte de todas las revisiones, y la fecha y el estado de su última revisión, el más revisado primero, para que los sitios que llevan el ritmo de revisión, y los sitios sin ninguna revisión, sean una imagen de todo el registro, no un conteo del diario
- Registramos una **revisión** de un sitio en segundos: la fecha, un estado elegido entre en línea, caído, cambiado o problema, y una nota, con las notas de cambio viviendo en ese campo de nota
- Vemos un **panel** para cada sitio: los días restantes hasta el vencimiento del certificado, una señal de vencido una vez pasada la fecha, una señal de vence pronto desde los 30 días, y el último estado registrado con su fecha
- Guardamos un **registro de prueba con fechas**: cada revisión registrada, de la más reciente a la más antigua, cada una ligada a su sitio, su fecha, su estado y su nota
- Construimos un **informe semanal** solo desde el registro: sitios seguidos, revisiones registradas en los últimos 7 días con sus estados, vencimientos de certificado en 30 días nombrados con sus fechas y su responsable de la renovación cuando está en el registro, sitios sin revisión en los últimos 7 días nombrados, y sitios sin responsable de la renovación nombrado, para que los huecos se vean en lugar de olvidarse
- Redactamos ese informe en **español, inglés o francés**, en el idioma elegido en la barra de idiomas
- Exportamos o importamos una **copia de seguridad JSON** de todo, para que el registro completo pase de un dispositivo a otro y siga siendo recuperable

## Para quién lo construimos

Equipos pequeños, estudios, profesionales independientes y propietarios de sitios que cuidan un sitio web o varios, y que quieren una respuesta clara, sobre papel, a qué se revisó esta semana y qué necesita atención después. El registro sirve a cualquier persona que hoy revisa sitios a mano y está cansada de probar esas revisiones de memoria, desde hilos de mensajes o notas sueltas.

## Idiomas, como debe ser

La interfaz lleva el conjunto completo de idiomas de OVIA: un **selector de 76 idiomas**, el inglés como fuente, los textos de interfaz en francés y español redactados a mano, y los otros 73 idiomas pasando por el mismo flujo de traducción que el sitio de OVIA. El informe semanal sigue redactado en **español, inglés o francés**, en el idioma redactado a mano elegido para él, no solo los botones y los títulos. La interfaz y el texto del informe, en cada uno de esos tres idiomas, están escritos en ese idioma, sin pasar por una traducción automática palabra por palabra.

## Cómo funciona la ventaja

- **Sus datos se acumulan aquí.** Cada sitio añadido y cada revisión registrada hacen más sólido el siguiente informe semanal. Un historial con fechas de revisiones es un registro que una libreta en blanco no puede igualar, porque el historial en sí es la prueba.
- **La profundidad lingüística es el nicho.** Los registros de vigilancia y las herramientas de estado suelen tratar los demás idiomas como un añadido tardío. Escribimos todo el flujo y el informe, en español, inglés y francés desde el principio, y la interfaz lleva 76 idiomas.
- **La cuenta atrás de los certificados también se acumula.** Cada sitio lleva su propia fecha de vencimiento, así que la presión de renovación se lee en el propio registro, con semanas de antelación, en lugar de llegar por sorpresa el día en que un certificado cae.
- **El responsable también forma parte del registro.** Una fecha sin nombre adjunto es un aviso que nadie posee. El responsable de la renovación está en el mismo registro que la fecha de vencimiento, así que la cuenta atrás apunta a una persona, y los sitios que aún carecen de uno permanecen visibles en la vista y el informe hasta que cada certificado tenga un nombre.
- **La antigüedad también forma parte del registro.** Un sitio que nadie ha mirado en un mes es un hueco que el propio registro debe nombrar. La vista Por última revisión agrupa cada sitio según la edad de su última revisión, para que el ritmo semanal lea sus propios fallos antes de que se conviertan en un certificado vencido o una página rota.
- **El vencimiento se relee, no se recuerda.** Una fecha de certificado sentada en una tabla se pasa por alto con facilidad. La vista Por vencimiento del certificado agrupa cada sitio según la cercanía de su fecha, vencido, vencimiento dentro de la ventana de renovación de 30 días, vencimiento más tarde, o sin ninguna fecha, para que lo que debe renovarse primero se lea en el registro de un vistazo.
- **El estado se relee, no se busca.** Una señal de caído o problema sentada en una fila de la tabla se pasa por alto con facilidad cuando el registro crece. La vista Por último estado agrupa cada sitio según lo que encontró su última revisión, para que lo que debe corregirse primero se lea en el registro de un vistazo, y un sitio sin ninguna revisión se queda en su propio grupo en lugar de parecer en orden.
- **La cobertura se relee, no se supone.** Un total de revisiones no dice nada del lugar donde cayeron las revisiones. La vista Revisiones por sitio relee cada revisión hacia el sitio al que pertenece, para que un sitio revisado cada semana y un sitio nunca revisado queden lado a lado en el registro, y el ritmo semanal se juzgue sitio por sitio, no por su total.
- **Los huecos también se acumulan.** El informe semanal nombra los sitios sin revisión en los últimos 7 días. Una rutina que nombra sus propios huecos se vuelve más difícil de abandonar, semana tras semana.
- **Se integra en el ritmo semanal.** Revisar sitios e informar sobre esas revisiones no son tareas puntuales; son un ritmo. Una herramienta situada en ese ritmo permanece.
- **Los clientes lo ven.** Un informe semanal construido desde un registro con fechas se lee de otro modo que una garantía verbal. La prueba viaja, y la herramienta se descubre a través de los propios informes.

## Local ante todo y privado

No hay cuenta ni servidor. Todo se guarda solo en el almacenamiento local del navegador, en el dispositivo donde se usa la herramienta. Nada se envía a ninguna parte. La herramienta no hace ninguna solicitud a los sitios de la lista: registrar una revisión nunca contacta con el sitio nombrado. Exporte una copia de seguridad con regularidad, e impórtela en otro dispositivo cuando haga falta.

## Uso

Abra la herramienta, añada cada sitio una vez con su fecha de vencimiento de certificado y el nombre de la persona que lo renueva, registre una revisión cada vez que se mire un sitio, y construya el informe semanal al final de la semana. Ningún paso de registro se interpone en el camino.

## La versión gestionada: Prove It on Paper

El Registro de vigilancia de sitios es la puerta de entrada gratuita a **Prove It on Paper**, el sistema de OVIA para registros que valen como prueba: registros con fechas, informes claros y pruebas guardadas en orden. En la herramienta gratuita, las revisiones quedan en nuestras manos, a propósito. En la versión gestionada, la vigilancia en sí se hace para el cliente: revisiones realizadas con un ritmo fijado, resultados registrados en el mismo tipo de registro con fechas, fechas de certificado seguidas antes de su vencimiento, e informe semanal entregado desde el registro. La herramienta gratuita sigue siendo gratuita en cualquier caso; la versión gestionada está ahí cuando la rutina merece delegarse, y el registro construido aquí muestra exactamente cómo es esa rutina.

## Licencia

MIT, ver `LICENSE`.
