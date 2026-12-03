# La pregunta que nadie en la sala pudo responder

[English version](the-question-no-one-could-answer.md)

A las 9:04 del lunes, en una reunión urgente, el director de seguridad puso en pantalla una sola línea del registro, hallada al rastrear una discrepancia: un agente de IA había ejecutado una acción que nadie había autorizado.

El director de riesgos miró al de tecnología. El de tecnología miró al arquitecto. El arquitecto miró la pantalla.

Ninguna alarma había sonado. No tenía por qué: las credenciales parecían legítimas, el sistema era el correcto y todo ocurrió en horario hábil. Para todas las defensas del banco, no había pasado nada.

Entonces alguien hizo la pregunta:

—¿Quién de nosotros le fijó los límites a ese agente?

## La respuesta que no llegó

El director de tecnología podía decir qué había hecho el agente.

El arquitecto, en qué plataforma había actuado.

El director de seguridad, qué controles había pasado.

El director de riesgos, quién debía haber autorizado esa acción.

Cuatro respuestas ciertas, y ninguna era la respuesta.

La sala es inventada. La pregunta no. Sale del marco que la OCC publicó el 4 de noviembre para sus examinadores (Boletín 2026-54): qué acciones está autorizado a ejecutar cada agente, quién lo supervisa y quién es responsable de su uso.

## Lo que hace falta

Esa respuesta no viene con ninguna plataforma, porque cada plataforma mantiene sus propias reglas y su propio registro. Hace falta una arquitectura del propio banco: límites fijados por personas identificadas por su nombre; una respuesta decidida de antemano para cuando un agente alcance un límite; y un registro de cada acción, en la propia infraestructura del banco, que la auditoría interna y los examinadores pueden leer. El banco de aquella sala no la tenía. Pero esa arquitectura ya está escrita.

## La respuesta tiene nombre

Se llama AGOF™ y es para el banco que quiere responder esa pregunta con una arquitectura implementada por sus propios ingenieros, dentro de su propia infraestructura, sin depender de ninguna plataforma, de ningún proveedor de modelos ni de PRASOL. Es una especificación arquitectónica, licenciada como propiedad intelectual.

## El mismo banco, con esa arquitectura

En un banco con esa arquitectura, todo agente cuyas acciones alcancen sus sistemas queda gobernado por la autoridad del banco, no por la suya propia. En el momento en que alcanza un límite se aplica la respuesta decidida de antemano, que puede ser remitir la solicitud a una persona designada para que decida. Y todo queda en un registro inmutable: qué agente actuó, bajo la autoridad de quién, dentro de qué límites, quién los fijó y qué ocurrió. La irregularidad no habría ocurrido, y la reunión del lunes nunca se habría celebrado.

## Dónde verlo

Situamos AGOF™ junto a cada uno de los dieciséis componentes del marco de la OCC. La tabla es pública: https://github.com/Kiko1961/agentic-governance-for-banks-agof-occ-2026-54/blob/main/README.es.md

La edición bancaria del resumen ejecutivo y la evidencia pública de conformidad están disponibles previa solicitud, por escrito: rafatala@prasol-logic.com.

Rafael Talavera · Autor de AGOF™ · Manager, PRASOL LLC · prasol-logic.com

AGOF™: concebido en febrero de 2026; primeros documentos de especificación, marzo de 2026. © 2026 PRASOL LLC.
