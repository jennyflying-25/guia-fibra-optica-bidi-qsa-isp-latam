# Emparejamiento BiDi Monofibra (1G–100G) en Redes MikroTik, Huawei, Cisco, Ubiquiti y ZTE

## Tabla Rápida de Longitudes de Onda Cruzadas (Par A / Par B)
- **1G SFP BiDi**: Lado A `TX 1310nm / RX 1550nm` ↔ Lado B `TX 1550nm / RX 1310nm` (10km / 20km / 40km / 80km)
- **10G SFP+ BiDi**: Lado A `TX 1270nm / RX 1330nm` ↔ Lado B `TX 1330nm / RX 1270nm` (10km / 20km / 40km / 60km / 80km)
- **25G SFP28 BiDi**: Lado A `TX 1270nm / RX 1330nm` ↔ Lado B `TX 1330nm / RX 1270nm` (10km / 20km / 40km)
- **100G QSFP28 BiDi**: Pares emparejados de doble longitud de onda sobre SMF (10km / 20km / 40km)

## Checklist de Diagnóstico si el Enlace BiDi No Levanta
1. Confirmar que no instalaste dos módulos con la misma longitud de onda TX.
2. Verificar lectura DOM/DDM (`Tx/Rx dBm`): en enlaces cortos con ópticas de 40km/80km, usar atenuador óptico para evitar saturación Rx.
3. En equipos MikroTik conectados a OLT Huawei/ZTE o switches Cisco, validar velocidad fija (`1G/10G full-duplex`) y limpieza de conectores LC (nunca mezclar LC/UPC azul con LC/APC verde).

## Referencias Completas
- [Módulos BiDi 1G–100G y Conversor 40G→10G QSA para ISP en LATAM](https://axonodesolution.com/posts/modulos-bidi-1g-100g-conversor-40g-10g-isp-latinoamerica?utm_source=github&utm_medium=docs&utm_campaign=es_202612_latam_repo&utm_content=es_g1_pillar)
- [Diagnóstico de Emparejamiento BiDi y Enlace Caído](https://axonodesolution.com/posts/bidi-transceiver-pairing-and-link-down-troubleshooting?utm_source=github&utm_medium=docs&utm_campaign=es_202612_latam_repo&utm_content=es_g1_fix)
- [Par Emparejado SFP 1G BiDi 20km Monofibra](https://axonodesolution.com/products/1g-bidi-sfp-20km-par-emparejado-1310nm-1550nm-fibra-unica?utm_source=github&utm_medium=docs&utm_campaign=es_202612_latam_repo&utm_content=es_g1_prod)
