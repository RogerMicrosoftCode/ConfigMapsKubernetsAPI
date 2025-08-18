# ConfigMap Mínimo para APIM Self-Hosted Gateway

## ConfigMap con Configuración Completa

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: apim-gateway-config
  namespace: apim-gateway
data:
  # Configuración principal del gateway
  gateway-config.json: |
    {
      "gateway": {
        "id": "my-eks-gateway-001",
        "name": "EKS-Gateway-Production", 
        "location": {
          "name": "AWS-EKS-Cluster",
          "countryOrRegion": "US"
        }
      },
      "runtime": {
        "offline_mode": true,
        "cache_ttl": 3600,
        "startup_timeout": 120,
        "health_check_path": "/internal-status-0123456789abcdef"
      }
    }

  # Cache de APIs para modo offline
  apis-cache.json: |
    {
      "apis": [
        {
          "id": "customers-api",
          "name": "Customers API",
          "path": "/customers",
          "protocols": ["https"],
          "operations": [
            {
              "id": "get-customers",
              "method": "GET",
              "urlTemplate": "/customers",
              "backend": "https://backend.company.com/api/customers"
            },
            {
              "id": "get-customer-by-id", 
              "method": "GET",
              "urlTemplate": "/customers/{id}",
              "backend": "https://backend.company.com/api/customers/{id}"
            }
          ]
        },
        {
          "id": "health-api",
          "name": "Health Check API",
          "path": "/health",
          "protocols": ["https"],
          "operations": [
            {
              "id": "health-check",
              "method": "GET", 
              "urlTemplate": "/health",
              "backend": "https://backend.company.com/health"
            }
          ]
        }
      ]
    }

  # Políticas de seguridad y transformación
  policies-cache.json: |
    {
      "policies": [
        {
          "id": "rate-limit-policy",
          "type": "rate-limit",
          "configuration": {
            "calls": 100,
            "renewal-period": 60
          }
        },
        {
          "id": "cors-policy", 
          "type": "cors",
          "configuration": {
            "allowed-origins": ["https://webapp.company.com"],
            "allowed-methods": ["GET", "POST", "PUT", "DELETE"],
            "allowed-headers": ["Content-Type", "Authorization"]
          }
        }
      ]
    }
```

## Secret con Datos Sensibles

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: apim-gateway-secret
  namespace: apim-gateway
type: Opaque
data:
  # Gateway ID (base64: my-eks-gateway-001)
  gateway-id: bXktZWtzLWdhdGV3YXktMDAx
  # Token APIM (ejemplo base64)
  access-token: R1d5LTEyMzQ1Njc4OTBhYmNkZWZnaGlqa2xtbm9wcXJzdHV2d3h5ejEyMzQ1Njc4OTA=
  # Connection string de respaldo
  connection-string: R2F0ZXdheUlkPW15LWVrcy1nYXRld2F5LTAwMTtFbmRwb2ludD1odHRwczovL3lvdXItYXBpbS5henVyZS1hcGkubmV0
```

## Deployment con Configuración Resiliente

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: apim-gateway
  namespace: apim-gateway
spec:
  replicas: 2
  selector:
    matchLabels:
      app: apim-gateway
  template:
    metadata:
      labels:
        app: apim-gateway
    spec:
      # Init container para validar configuración
      initContainers:
      - name: config-validator
        image: alpine:3.18
        command: ["/bin/sh", "-c"]
        args:
        - |
          echo "Validating gateway configuration..."
          if [ ! -f /app/config/gateway-config.json ]; then
            echo "ERROR: Gateway config not found"
            exit 1
          fi
          
          # Extraer Gateway ID del config
          GATEWAY_ID=$(cat /app/config/gateway-config.json | grep '"id"' | head -1 | sed 's/.*"id": *"\([^"]*\)".*/\1/')
          echo "Found Gateway ID: $GATEWAY_ID"
          
          # Verificar que coincida con el secret
          SECRET_GATEWAY_ID=$(cat /app/secrets/gateway-id)
          if [ "$GATEWAY_ID" = "$SECRET_GATEWAY_ID" ]; then
            echo "Gateway ID validated successfully"
            echo "$GATEWAY_ID" > /app/data/gateway-id-validated
          else
            echo "ERROR: Gateway ID mismatch"
            exit 1
          fi
        volumeMounts:
        - name: config-volume
          mountPath: /app/config
        - name: secret-volume
          mountPath: /app/secrets
        - name: data-volume
          mountPath: /app/data

      containers:
      - name: apim-gateway
        image: mcr.microsoft.com/azure-api-management/gateway:2.5.0
        
        env:
        # Configuración estándar APIM
        - name: config.service.endpoint
          value: "https://your-apim.management.azure-api.net/subscriptions/{subscription}/resourceGroups/{rg}/providers/Microsoft.ApiManagement/service/{service}"
        - name: config.service.auth
          valueFrom:
            secretKeyRef:
              name: apim-gateway-secret
              key: access-token
        
        # Configuración para modo offline
        - name: GATEWAY_ID
          valueFrom:
            secretKeyRef:
              name: apim-gateway-secret
              key: gateway-id
        - name: OFFLINE_MODE_ENABLED
          value: "true"
        - name: CONFIG_CACHE_PATH
          value: "/app/cache"
        - name: LOCAL_CONFIG_PATH
          value: "/app/config"
        
        ports:
        - name: http
          containerPort: 8080
        - name: https
          containerPort: 8081
        
        # Health checks
        livenessProbe:
          httpGet:
            path: /internal-status-0123456789abcdef
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 30
        
        readinessProbe:
          httpGet:
            path: /internal-status-0123456789abcdef
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 10
        
        volumeMounts:
        - name: config-volume
          mountPath: /app/config
          readOnly: true
        - name: secret-volume
          mountPath: /app/secrets
          readOnly: true
        - name: cache-volume
          mountPath: /app/cache
        - name: data-volume
          mountPath: /app/data

      volumes:
      - name: config-volume
        configMap:
          name: apim-gateway-config
      - name: secret-volume
        secret:
          secretName: apim-gateway-secret
      - name: cache-volume
        emptyDir: {}
      - name: data-volume
        persistentVolumeClaim:
          claimName: apim-gateway-data
```

## PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: apim-gateway-data
  namespace: apim-gateway
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
  storageClassName: gp3
```

## Elementos Críticos del ConfigMap

### 1. `gateway-config.json`
- Contiene el **Gateway ID** (`my-eks-gateway-001`) que es lo que se pierde al reiniciar
- Configuración de runtime para modo offline
- Parámetros de timeout y health checks

### 2. `apis-cache.json`
- Define las APIs que puede servir autónomamente (customers, health)
- Endpoints y métodos HTTP específicos
- Backends de destino para cada operación

### 3. `policies-cache.json`
- Políticas de seguridad (rate limiting, CORS)
- Configuraciones que aplicará sin consultar Azure
- Reglas de transformación y validación

## Lo Más Importante

- **Gateway ID en el ConfigMap** debe coincidir con el **Gateway ID en el Secret**
- El **init container valida** que ambos IDs coincidan antes de arrancar
- Las **variables de entorno** (`OFFLINE_MODE_ENABLED`, `LOCAL_CONFIG_PATH`) instruyen al gateway para usar configuración local
- El **PersistentVolume** mantiene datos críticos entre reinicios

**Con esta configuración, cuando los pods se reinicien, tendrán acceso inmediato al Gateway ID y configuración de APIs, eliminando el problema que describes.**
