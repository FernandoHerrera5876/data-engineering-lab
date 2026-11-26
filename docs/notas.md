# Notas Importantes

Crear un `entorno virtual`

```powershell
python -m venv .venv
```

Activar un `entorno virtual`

```powershell
.\.venv\Scripts\Activate.ps1
```

- Verificar versión de python
```bash
    python --version
```

- Verificar version de pip
```bash
    pip --version
```

- Instalar pandas con una versión específica

```bash
    pip install pandas==3.0.6
```

- Verificar la version de pandas instalada
```bash
    pip show pandas
```

# Diferencia entre cargas

- **FULL:** El archivo contiene el estado completo que debe remplazar a las tablas; podemos vaciar y volver a insertar
- **APPEND:** Se reciben registros adicionales; no se borran los existentes, pero se debe definir que hacer con duplicados si llega de nuevo el mismo archivo.
- **INCREMENTAL:** Tambien considera modificaciones de ventas existentes