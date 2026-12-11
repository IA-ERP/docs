<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./logo/dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./logo/light.svg" />
  <img alt="IA ERP" src="./logo/light.svg" height="36" />
</picture>

# IA ERP — API Pública de DTE (Chile)

Documentación oficial y contrato **OpenAPI 3.1 (v2.0.0 — IA ERP V8)** de la API REST de Facturación Electrónica ante el SII de Chile (**Boletas 39/41, Facturas 33/34, Guías 52, Notas de Débito 56 y Notas de Crédito 61**), compatible con **Facturación de Mercado (CAF)** y **Facturador Gratuito Centralizado SII**.

| Recurso | Enlace |
|---|---|
| Documentación interactiva | [docs.ia-erp.cl](https://docs.ia-erp.cl) |
| Contrato OpenAPI 3.1 | [openapi.json](./openapi.json) · `https://dte.ia-erp.cl/openapi.json` |
| Guía optimizada para LLMs | `https://docs.ia-erp.cl/llms.txt` · `https://dte.ia-erp.cl/llms.txt` |
| Estado del servicio en vivo | [status.ia-erp.cl](https://status.ia-erp.cl) |
| Plataforma IA ERP | [ia-erp.cl](https://ia-erp.cl) |

## Por qué está diseñada para producción desde el día 1

- **Idempotencia obligatoria (`Idempotency-Key`):** reintentos de webhooks de Webpay, Mercado Pago o Flow nunca generan doble emisión en el SII. Deduplicación por empresa y entorno con conciliación automática y código `idempotency_uncertain` ante cortes de red.
- **Sandbox real sin riesgo (`sk_test_`):** valida RUT chileno (dígito verificador mod-11), reglas SII por tipo de documento, cálculo neto/IVA 19%, y entrega PDF y XML de prueba sin tocar el SII ni descontar cuota.
- **Errores estándar RFC 9457 (`application/problem+json`):** cada respuesta de error entrega `type` (`urn:ia-erp:api:<code>`), `code` estable y trazabilidad `X-Request-ID`.
- **Autocompletado tributario SII:** `GET /v1/contribuyente/{rut}` devuelve razón social y giros oficiales del SII para simplificar tu checkout de Factura 33.
- **Custodia y descarga directa:** PDF timbrado (copia tributaria o `?cedible=true`) y XML firmado descargables por UUID estable.
- **Incluida en el plan base:** sin cobros por certificación aparte; incluida en el plan mensual de IA ERP (**1 UF + IVA/mes**, cuota base de 1.000 documentos mensuales en producción y Sandbox ilimitado).

## Inicio rápido (Boleta Electrónica 39)

```bash
curl -X POST https://dte.ia-erp.cl/v1/dte \
  -H "Authorization: Bearer $IA_ERP_API_KEY" \
  -H "Idempotency-Key: ORD-2026-00481" \
  -H "Content-Type: application/json" \
  -d '{
    "tipo_dte": 39,
    "referencia_externa": "ORD-2026-00481",
    "precios_incluyen_iva": true,
    "items": [
      { "nombre": "Taladro Inalámbrico 18V", "cantidad": 1, "precio_unitario": 89990 }
    ],
    "despacho": 4990
  }'
```

## Estructura de la documentación

- `introduction.mdx`: visión general, requisitos y preguntas frecuentes.
- `quickstart.mdx`: emisión paso a paso en cURL, TypeScript/Node, Python y PHP/Laravel.
- `autenticacion.mdx`: prefijos `sk_live_` y `sk_test_`, scopes (`dte:emit`, `dte:read`) y rotación de llaves.
- `idempotencia-y-errores.mdx`: garantía de cero doble emisión, cuotas mensuales y catálogo RFC 9457.
- `guias/boleta-factura-nc.mdx`: Boleta 39, Factura 33 con precios netos y Nota de Crédito 61.
- `guias/integracion-pasarelas.mdx`: patrones de integración con Webpay Plus, Mercado Pago y Flow.
- `seguridad.mdx`: protección de credenciales, aislamiento y continuidad operativa.
- `openapi.json`: especificación OpenAPI 3.1 generada directamente desde los contratos del servidor.
