# Shortcut "Budget +" para Apple Watch

## Qué hace
Un tap en el reloj → elige categoría → registra en Firebase → confirmación.
Funciona en Apple Watch, iPhone y con Siri ("Hey Siri, Budget +").

## Crear el Shortcut (en iPhone)

### Abrir Shortcuts
1. Abrir la app **Atajos** (Shortcuts) en el iPhone
2. Tap **+** (nuevo atajo)
3. Nombre: **Budget +**

### Paso 1: Menú de categorías
1. Buscar acción **"Elegir de un menú"** (Choose from Menu)
2. Prompt: `Categoría`
3. Opciones:
   - `🍽️ Restaurante`
   - `☕ Café`
   - `🛵 Domicilios`
   - `👕 Ropa`

### Paso 2: Dentro de CADA opción del menú, agregar:

#### Para "🍽️ Restaurante":
1. Acción **"Texto"**: `restaurante`
2. Acción **"Establecer variable"**: nombre `categoria`, valor: Texto

#### Para "☕ Café":
1. Acción **"Texto"**: `cafe`
2. Acción **"Establecer variable"**: nombre `categoria`, valor: Texto

#### Para "🛵 Domicilios":
1. Acción **"Texto"**: `domicilios`
2. Acción **"Establecer variable"**: nombre `categoria`, valor: Texto

#### Para "👕 Ropa":
1. Acción **"Texto"**: `ropa`
2. Acción **"Establecer variable"**: nombre `categoria`, valor: Texto

### Paso 3: Después del menú (fuera de las opciones)

1. Acción **"Fecha actual"** → formato personalizado: `yyyy-MM`
   - Establecer variable: `mes`

2. Acción **"Fecha actual"** → formato personalizado: `d`
   - Establecer variable: `dia`

3. Acción **"Obtener contenido de URL"** (Get Contents of URL):
   - URL (sin secretos):
   ```
   https://cali-gastro-default-rtdb.firebaseio.com/budget-counter/entries/MES.json
   ```
   (reemplazar `MES` con la variable `mes`)

   - Método: **POST**
   - Cuerpo: **JSON**
   - Campos:
     - `cat` → variable `categoria`
     - `ts` → Acción "Fecha actual" como Unix Epoch (milisegundos)
     - `day` → variable `dia`
     - `k` → la clave del Atajo (vive solo en el Atajo y en las reglas de Firebase; nunca en este repositorio)

   Para que funcione sin secreto, las reglas de la base deben permitir **agregar** registros en
   `budget-counter/entries/<mes>` cuando llega la clave correcta y una categoría existente.
   No permiten leer, cambiar ni borrar nada.

4. Acción **"Mostrar notificación"**:
   - Título: `Budget +`
   - Cuerpo: `✅ Registrado` (o concatenar con la variable de la opción elegida)

### Paso 4: Configurar para Apple Watch
1. Tap en el nombre "Budget +" arriba
2. Activar **"Mostrar en Apple Watch"**
3. Elegir un ícono (💰) y color (azul)

### Paso 5: Complicación en el reloj (opcional)
1. En el Apple Watch, personalizar la esfera
2. Agregar complicación → Atajos → Budget +
3. Un tap en la esfera ejecuta el Shortcut directo

## Verificar
1. Ejecutar el Shortcut desde iPhone → elegir "☕ Café"
2. Abrir la PWA (Budget Counter) → debe aparecer el registro
3. Ejecutar desde Apple Watch → mismo resultado

## URL de la PWA
https://mateob6.github.io/budget-tracker/

## Notas
- El Watch necesita conectividad (iPhone cerca o WiFi) para el POST
- Para ver conteos y progreso, abrir la PWA en el iPhone
- Los registros del Shortcut y la PWA van al mismo Firebase — conteos unificados
