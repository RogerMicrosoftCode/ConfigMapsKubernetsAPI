# ConfigMapsKubernetsAPI
Datos Críticos del ConfigMap:
1. gateway-config.json - Contiene el Gateway ID (my-eks-gateway-001) que es lo que se pierde al reiniciar, junto con configuración de runtime para modo offline.
2. apis-cache.json - Define las APIs que puede servir autónomamente (customers, health) con sus endpoints y métodos HTTP.
3. policies-cache.json - Políticas de seguridad (rate limiting, CORS) que aplicará sin consultar Azure.

Lo Más Importante:

Gateway ID en el ConfigMap debe coincidir con el Gateway ID en el Secret

El init container valida que ambos IDs coincidan antes de arrancar

Las variables de entorno (OFFLINE_MODE_ENABLED, LOCAL_CONFIG_PATH) instruyen al gateway para usar configuración local

El PersistentVolume mantiene datos críticos entre reinicios

EJEMPLO CODIGO

