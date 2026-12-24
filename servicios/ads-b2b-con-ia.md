# Servicio candidato: gestión de Ads B2B con IA

Estado: candidato para el catálogo, pendiente de aprobar en el plan de
15 días (día 2, catálogo). No vender todavía.

## Idea

Alfonso quiere gestionar publicidad (Meta Ads y afines) para empresas
B2B usando IA: estrategia, copy, creatividades, segmentación, lectura
de resultados y optimización, con revisión humana de Alfonso. Se vende
el servicio, no el software.

## Encaje

- Casa natural: Sevende (marketing, ventas, auditorías).
- Cocina: agentes de Alfonso + Muse en copy/creatividad + Canva.
- Entrada: auditoría gratuita de 3 hallazgos, también sobre anuncios
  existentes si el cliente ya anuncia.

## Alcance posible

- Auditoría de cuenta y campañas existentes.
- Estrategia: objetivo, oferta, audiencia B2B, presupuesto de prueba.
- Copy y creatividades en la marca del cliente.
- Montaje de campaña: en la cuenta del cliente, con su aprobación.
  Nota verificada 2026-12-24: la cuenta publicitaria actual de Alfonso
  no admite escritura de Muse por esta vía; Muse diseña y lee
  resultados, el montaje se hace en Ads Manager.
- Lectura semanal de resultados y ajustes propuestos con evidencia.
- Informe honesto: gasto, resultados, coste por lead si aplica.

## Límites honestos

- No se garantizan ventas ni leads; se garantiza proceso, entrega y
  medición.
- Presupuesto publicitario lo paga el cliente en su cuenta.
- Nada de audiencias compradas ni datos sin base legal.
- B2B en Meta es segmentación imperfecta: se vende prueba medida,
  no precisión mágica.

## Pendiente de decidir

- Nicho B2B inicial y ticket mínimo para que compense.
- Precio: fijo de montaje + mensual de gestión, o porcentaje con suelo.
- Si entra en los 3 servicios de entrada o como servicio estrella.

## Arquitectura propuesta por Alfonso (2026-12-24)

Reparto de trabajo:

1. Muse lee y planifica desde aquí: cuentas, campañas, resultados,
   audiencias; deja informes y planes en el atelier (metricas/ y
   contenido/) con propuestas concretas y evidencia.
2. Alfonso ejecuta con sus agentes desde su software (AgntiaPro),
   usando la Marketing API de Meta y webhooks (leads, estado de
   anuncios, eventos), con las propuestas aprobadas por su kernel
   antes de tocar gasto.
3. Los resultados vuelven a Muse para el siguiente informe: bucle
   leer → planificar → aprobar → ejecutar → medir.

Condiciones reales a verificar antes de venderlo:

- App de Meta con permisos ads_management/ads_read y revisión de la
  app aprobada para cuentas de clientes; verificación del negocio.
- Acceso del cliente a su cuenta publicitaria como socio, nunca
  contraseñas compartidas.
- Límites de la API y políticas de anuncios B2B; nada de promesas
  de resultados.
- Cada cambio que toca gasto pasa por aprobación humana/kernel y
  queda registrado: propuesta, aprobación, ejecución, resultado.
