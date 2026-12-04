# Base de Datos de Plataforma de Financiación Colectiva (Crowdfunding)



Proyecto enfocado en la modelación Entidad-Relación (DER / MER) e implementación de base de datos relacional para una plataforma de micromecenazgo o financiación colectiva (crowdfunding), administrando usuarios (creadores y aportantes), proyectos postulados, niveles de recompensa ofrecidos y las aportaciones/transacciones monetarias realizadas.

---

## Descripción

El sistema modela una estructura de datos relacional para la gestión operativa y financiera de una plataforma de crowdfunding. Permite registrar a los usuarios participantes, la publicación y administración de campañas o proyectos de financiamiento, la definición de diferentes niveles de recompensas según el monto aportado, y el registro detallado de las contribuciones monetarias efectuadas por los mecenas hacia cada proyecto y recompensa.

---

## Funcionalidades e Implementación

### Entidades y Atributos

* Usuario:


* id_usuario: Clave primaria única identificadora del usuario en la plataforma.


* nombre: Nombre del usuario.


* correo electronico: Dirección de correo electrónico asociada a la cuenta.


* pais: País de residencia o radicación del usuario.


* datos de cobro: Información bancaria o de pasarela de pago para la recepción o realización de fondos.


* Rol: Perfil o rol del usuario en el sistema (ej. creador, patrocinador/mecenas, administrador).




* Proyecto:


* id_codigo proyecto: Clave primaria identificadora de la campaña o proyecto de financiamiento.


* titulo: Nombre o título del proyecto.


* categoria: Área o rubro del proyecto (ej. tecnología, arte, videojuegos, cine).


* descripción: Explicación detallada sobre la propuesta y metas del proyecto.


* objetivo financiero: Meta monetaria requerida para alcanzar el financiamiento exitoso.


* fecha inicio: Fecha de apertura de la campaña de recaudación.


* fecha cierre: Fecha límite estipulada para alcanzar el objetivo financiero.


* estado financiación: Estado actual de la campaña (ej. activa, financiada, cancelada, pausada).




* Recompensa:


* id_recompensa: Clave primaria única identificadora del nivel de recompensa.


* titulo: Denominación o nombre de la recompensa offered.


* descripcion: Detalle de los beneficios o artículos incluidos en la recompensa.


* valor minimo: Monto mínimo requerido para acceder a este nivel de beneficio.


* cantidad maxima: Límite o cupo disponible de unidades de esta recompensa.




* Aporte:


* id_aporte: Clave primaria única del registro de la aportación económica.


* monto aportado: Importe financiero transferido por el mecenas.


* fecha de transacción: Fecha en que se procesó el pago.


* hora transacción: Hora específica en que se efectivizó la contribución.





---

## Relaciones del Modelo

1. Usuario ↔ Proyecto (Relación 1:N):


* Un usuario (en su rol de creador) puede publicar y administrar múltiples proyectos dentro de la plataforma, pero cada proyecto es promovido por un único usuario responsable.




2. Proyecto ↔ Recompensa (Relación 1:N):


* Un proyecto puede ofrecer múltiples niveles o tipos de recompensas según los distintos aportes, pero cada recompensa pertenece a un único proyecto en particular.




3. Usuario ↔ Aporte (Relación 1:N):


* Un usuario (en su rol de mecenas o aportante) puede realizar múltiples aportes económicos en la plataforma, pero cada transacción o aporte es efectuado por un único usuario.




4. Proyecto ↔ Aporte (Relación 1:N):


* Un proyecto puede recibir contribuciones de múltiples mecenas a través de diversos aportes, quedando cada aporte dirigido a un proyecto concreto.




5. Recompensa ↔ Aporte (Relación N:1 / 1:N):


* Una recompensa específica puede ser seleccionada o adjudicada en múltiples aportes realizados por diferentes mecenas, quedando cada aporte vinculado a la recompensa elegida.



<img width="960" height="1280" alt="19" src="https://github.com/user-attachments/assets/2edc313a-5c71-498a-b024-ade6cd3565b4" />
