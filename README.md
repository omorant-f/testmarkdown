# 1. Párrafos y texto plano

Esto es un párrafo normal. El texto fluye de forma continua hasta que hay una línea en blanco.

Esto es un segundo párrafo. Para hacer un salto de línea sin crear un nuevo párrafo,  
se añaden dos espacios al final de la línea anterior.

---

# 2. Encabezados

# H1 — Título principal
## H2 — Sección
### H3 — Subsección
#### H4 — Sub-subsección
##### H5 — Nivel cinco
###### H6 — Nivel seis

---

# 3. Énfasis de texto

Texto en *cursiva* o _cursiva_.

Texto en **negrita** o __negrita__.

Texto en ***negrita y cursiva*** o ___negrita y cursiva___.

Texto ~~tachado~~.

Texto con `código inline`.

---

# 4. Listas no ordenadas

- Elemento A
- Elemento B
  - Elemento anidado B1
  - Elemento anidado B2
    - Elemento muy anidado B2a
- Elemento C

También con asteriscos:

* Item uno
* Item dos
* Item tres

---

# 5. Listas ordenadas

1. Primer paso
2. Segundo paso
   1. Sub-paso 2.1
   2. Sub-paso 2.2
3. Tercer paso
4. Cuarto paso

---

# 6. Listas de tareas (Task lists)

- [x] Diseñar la arquitectura
- [x] Configurar el proyecto
- [ ] Implementar el parser
- [ ] Escribir los tests
- [ ] Desplegar en producción

---

# 7. Citas (Blockquotes)

> Esto es una cita sencilla.

> Esto es una cita con **formato** dentro.
> Puede abarcar varias líneas.

> Cita de primer nivel
>
> > Cita anidada dentro de la primera
> >
> > > Cita triplemente anidada

---

# 8. Líneas horizontales

Con guiones:

---

Con asteriscos:

***

Con guiones bajos:

___

---

# 9. Enlaces

[Enlace básico](https://www.ejemplo.com)

[Enlace con título](https://www.ejemplo.com "Título del enlace")

[Enlace de referencia][ref1]

[ref1]: https://www.ejemplo.com "Referencia al final del documento"

URL automática: <https://www.ejemplo.com>

Email automático: <usuario@ejemplo.com>

---

# 10. Imágenes

![Texto alternativo](https://picsum.photos/600/300 "Imagen de ejemplo")

Con referencia:

![Logo][logo]

[logo]: https://picsum.photos/200/100 "Logo de referencia"

---

# 11. Código en bloque (Code blocks)

Sin lenguaje especificado:

```
función sin resaltado
  retorno 42
```

JavaScript:

```javascript
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

const resultado = fibonacci(10);
console.log(`El resultado es: ${resultado}`);
```

Python:

```python
def quicksort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left   = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right  = [x for x in arr if x > pivot]
    return quicksort(left) + middle + quicksort(right)

print(quicksort([3, 6, 8, 10, 1, 2, 1]))
```

Bash:

```bash
#!/bin/bash
for file in *.md; do
  echo "Procesando: $file"
  pandoc "$file" -o "${file%.md}.html"
done
```

JSON:

```json
{
  "nombre": "Editor Markdown",
  "versión": "1.0.0",
  "características": ["preview", "syntax highlight", "export"],
  "activo": true,
  "config": {
    "tema": "oscuro",
    "fuente": "JetBrains Mono"
  }
}
```

---

# 12. Tablas

Tabla básica:

| Nombre   | Edad | Ciudad     |
|----------|------|------------|
| Ana      | 28   | Madrid     |
| Carlos   | 34   | Barcelona  |
| Sofía    | 22   | Sevilla    |

Tabla con alineación:

| Elemento | Precio  | Cantidad | Total      |
|:---------|--------:|---------:|:----------:|
| Manzana  |  €0.50  |       10 |    €5.00   |
| Naranja  |  €0.80  |        5 |    €4.00   |
| Plátano  |  €0.30  |       20 |    €6.00   |
| **Total**|         |          |  **€15.00**|

---

# 13. Notas al pie (Footnotes)

Este texto tiene una nota al pie[^1].

Este otro también[^nota-larga].

[^1]: Esta es la nota al pie número 1.

[^nota-larga]: Esta es una nota al pie más extensa que puede contener
    múltiples líneas de texto con formato adicional.

---

# 14. HTML inline

Puedes mezclar HTML dentro del Markdown cuando sea necesario:

<details>
<summary>Haz clic para expandir</summary>

Este contenido está oculto por defecto y se revela al hacer clic.
Puede contener **markdown** dentro.

</details>

<br>

Texto con <sub>subíndice</sub> y <sup>superíndice</sup>.

<mark>Texto resaltado con HTML.</mark>

---

# 15. Definiciones (Definition Lists)

Término 1
:   Definición del primer término.

Término 2
:   Definición del segundo término, puede ser más larga.
:   Un término puede tener múltiples definiciones.

---

# 16. Abreviaturas

El estándar HTML describe la semántica de los documentos web.

*[HTML]: HyperText Markup Language

---

# 17. Matemáticas (LaTeX / KaTeX)

Fórmula inline: $E = mc^2$

Fórmula en bloque:

$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$

Ecuación más compleja:

$$
\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u
$$

Suma con notación sigma:

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
$$

---

# 18. Diagramas Mermaid

Diagrama de flujo:

```mermaid
flowchart TD
    A[Inicio] --> B{¿Condición?}
    B -- Sí --> C[Ejecutar acción A]
    B -- No --> D[Ejecutar acción B]
    C --> E[Fin]
    D --> E
```

Diagrama de secuencia:

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as App
    participant DB as Base de Datos

    U->>A: Solicita datos
    A->>DB: Consulta SQL
    DB-->>A: Resultado
    A-->>U: Respuesta JSON
```

Diagrama de Gantt:

```mermaid
gantt
    title Planificación del proyecto
    dateFormat  YYYY-MM-DD
    section Diseño
    Wireframes       :a1, 2024-01-01, 7d
    Mockups          :a2, after a1, 5d
    section Desarrollo
    Frontend         :b1, after a2, 14d
    Backend          :b2, after a2, 14d
    section QA
    Testing          :c1, after b1, 7d
```

---

# 19. Emojis

Soporte de emojis unicode: 🚀 ✅ ❌ ⚠️ 💡 🔥 📝 🎯

Con shortcodes (si el parser los soporta): :rocket: :check: :warning:

---

# 20. Escapes y caracteres especiales

Backslash para escapar: \*no es cursiva\*, \`no es código\`, \# no es encabezado

Entidades HTML: &amp; &lt; &gt; &copy; &mdash; &hellip;

---

# 21. Bloques de advertencia / Callouts

> **⚠️ Advertencia**
> Este es un bloque de advertencia usando cita con negrita.

> **💡 Consejo**
> Los callouts son extensiones no estándar; algunos parsers los soportan de forma nativa.

> **🚨 Error**
> Comprueba la sintaxis antes de continuar.

---

# 22. Combinaciones avanzadas

Tabla con código inline y énfasis:

| Método   | Firma                          | Descripción                    |
|----------|-------------------------------|--------------------------------|
| GET      | `GET /api/users`              | Obtiene **todos** los usuarios |
| POST     | `POST /api/users`             | *Crea* un nuevo usuario        |
| DELETE   | `DELETE /api/users/:id`       | ~~Elimina~~ un usuario         |

Lista con citas y código anidados:

1. Primer punto con `código` inline
   > Cita dentro de una lista ordenada
   ```js
   const x = 1;
   ```
2. Segundo punto con imagen:
   ![Mini imagen](https://picsum.photos/100/50)
3. Tercer punto con sub-lista y énfasis:
   - Item **negrita**
   - Item *cursiva*
   - Item `código`
