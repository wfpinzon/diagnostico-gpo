# ⚙️ Troubleshooting de Políticas de Grupo (GPOs) que no se Aplican

### 1. Síntoma Común
Un equipo o usuario no recibe configuraciones globales de la empresa, como las unidades de red mapeadas, la instalación de software corporativo en segundo plano o el fondo de pantalla institucional.

### 2. Diagnóstico y Comando de Fuerza

#### Paso A: Forzar la Actualización de Directivas
Ejecutar en la terminal del usuario afectado para intentar traer las políticas del Controlador de Dominio de inmediato:
```cmd
gpupdate /force
```

#### Paso B: Generar Reporte de Directivas Aplicadas (Análisis Profundo)
Si el comando anterior no surte efecto, genera un reporte detallado en HTML para analizar qué política está fallando, bloqueada o denegada:
```cmd
gpresult /h C:\temp\reporte_gpo.html
```
*(Abre el archivo `reporte_gpo.html` generado en el navegador del equipo).*

#### Paso C: Puntos Clave a Revisar en el Reporte
1. **Filtrado de Seguridad:** Verifica si el usuario o equipo pertenece al grupo de Active Directory correcto al que se le asignó la GPO.
2. **GPOs Rechazadas:** Revisa la sección de "Directivas denegadas". Si aparece "Filtro WMI" o "Acceso Denegado", la estructura de la Unidad Organizativa (OU) está mal asignada en el servidor.
3. **Errores de Conectividad:** Si muestra errores de red, ejecuta `nltest /dsgetdc:` para asegurar que la computadora tiene visibilidad directa hacia el Domain Controller.
