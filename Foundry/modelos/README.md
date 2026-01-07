# Proyecto de Modelos OpenAI

## Configuración

Este proyecto usa **User Secrets** de .NET para proteger las credenciales.

### Configurar User Secrets

1. Abre una terminal en el directorio del proyecto y ejecuta:

```powershell
dotnet user-secrets set "AzureOpenAI:DeploymentName" "Phi-4"
dotnet user-secrets set "AzureOpenAI:Endpoint" "https://tu-recurso.openai.azure.com/openai/v1/"
dotnet user-secrets set "AzureOpenAI:ApiKey" "TU-API-KEY-AQUI"
```

2. Ejecuta el proyecto:

```powershell
dotnet run
```

### Ver los secretos configurados

```powershell
dotnet user-secrets list
```

### Eliminar secretos

```powershell
dotnet user-secrets clear
```

### Ubicación del archivo secrets.json

Los secretos se almacenan fuera del proyecto en:
- Windows: `%APPDATA%\Microsoft\UserSecrets\ia900-modelos-secrets\secrets.json`
- Linux/Mac: `~/.microsoft/usersecrets/ia900-modelos-secrets/secrets.json`

## Seguridad

⚠️ **IMPORTANTE**: User Secrets:
- ✅ Almacena credenciales fuera del repositorio
- ✅ No requiere archivos adicionales en el proyecto
- ✅ Es la forma recomendada por Microsoft para desarrollo local
- ❌ Solo para desarrollo (no para producción)

Para producción usa Azure Key Vault o variables de entorno del sistema.
