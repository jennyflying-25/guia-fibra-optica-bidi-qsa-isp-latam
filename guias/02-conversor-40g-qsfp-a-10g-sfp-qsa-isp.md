# Cómo Aprovechar Puertos 40G QSFP+ con Conversores 40G→10G QSA

## Cuándo Conviene un Adaptador QSA Frente a Breakout MPO
- Cuando tienes puertos **40G QSFP+ libres** en tu router/switch de agregación (MikroTik CRS, Cisco, Arista, Huawei) y necesitas levantar un enlace **10G SFP+ monofibra BiDi** o **10G LR/ER/ZR** de larga distancia sin cambiar de chasis ni cablear MPO.
- Permite migrar de 10G a 40G en fases manteniendo compatibilidad con tu planta de fibra monomodo LC actual.

## Verificaciones Antes de Instalar
1. Confirmar que el puerto 40G del switch soporta velocidad de 10G mediante adaptador QSA.
2. Si el switch es Cisco y arroja error de transceptor no soportado, validar codificación específica del módulo SFP+ insertado dentro del QSA.

## Referencias Completas
- [Adaptador Conversor 40G QSFP+ a 10G SFP+ (QSA)](https://axonodesolution.com/products/40g-qsfp-plus-to-10g-sfp-plus-converter-qsa-adapter-a-fg-tg-sx-cvr?utm_source=github&utm_medium=docs&utm_campaign=es_202612_latam_repo&utm_content=es_g2_qsa)
- [Solución a Cisco Unsupported Transceiver](https://axonodesolution.com/posts/cisco-unsupported-transceiver?utm_source=github&utm_medium=docs&utm_campaign=es_202612_latam_repo&utm_content=es_g2_cisco)
