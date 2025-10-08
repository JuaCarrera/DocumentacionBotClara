# 🤖 Bot de Gestión de Proyectos – Universidad Mariana (v1.0)

![Node.js](https://img.shields.io/badge/Node.js-18.x-green?logo=node.js)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript)
![Docker](https://img.shields.io/badge/Docker-ready-blue?logo=docker)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Bot-success?logo=whatsapp)
![Estado](https://img.shields.io/badge/Versión-1.0-orange)

Este es un **bot de prueba (v1.0)** para la **gestión de proyectos de Ciencia, Tecnología e Innovación** en la **Universidad Mariana**.  
Funciona sobre **WhatsApp** y convierte documentos técnicos en conversaciones fáciles de entender.  

---

## 🎯 Objetivo
- Dar acceso rápido a normativa institucional.  
- Convertir procedimientos complejos en respuestas claras.  
- Apoyar a **profesores y estudiantes** en la gestión de proyectos.  

---

## 🛠️ Tecnologías utilizadas
- ⚡ **Node.js** – Entorno del bot.  
- 💬 **@builderbot/bot** – Framework de flujos conversacionales.  
- 📲 **@builderbot/provider-baileys** – Conexión con WhatsApp.  
- 📦 **Docker** – Despliegue portable.  
- 🗂️ **JSON** – Fuente de información institucional.  

---

## 📂 Estructura del Proyecto
```
📦 Bot-Proyectos
 ┣ 📂 data
 ┃ ┗ proyectos_estructurado_from_doc.json   # Información institucional
 ┣ 📂 src
 ┃ ┗ app.js                                # Lógica del bot y flujos
 ┣ 📄 package.json                          # Dependencias
 ┣ 📄 Dockerfile                            # Configuración contenedor
 ┗ 📄 README.md                             # Documentación
```

---

## 🔄 ¿Qué es un flujo?
Un **flujo** es como un **camino de conversación**.  
El bot escucha una **palabra clave** y responde según el flujo configurado.  

👉 **Ejemplo:**  
- Usuario: *hola* → Bot da la bienvenida.  
- Usuario: *objetivo* → Bot muestra objetivo y alcance.  
- Usuario: *paso 10* → Bot devuelve la actividad, responsable y producto del paso 10.  

---

## 🧩 Flujos en `app.js`

### 1. Flujo de bienvenida
```js
const welcomeFlow = addKeyword(['hola', 'buenas', 'hi', 'hello'])
  .addAnswer("🦉 Hola, soy Clara, tu guía en investigaciones.")
  .addAnswer("👉 Escribe *proyecto* para comenzar.")
```

### 2. Menú principal
```js
const proyectosFlow = addKeyword(['proyecto', 'convocatoria'])
  .addAnswer("📑 Bienvenido al asistente de *Gestión de Proyectos*")
  .addAnswer([
    "👉 *objetivo* — Objetivo y Alcance",
    "👉 *definicion* — Consultar definiciones",
    "👉 *condiciones* — Condiciones Generales",
    "👉 *paso* — Procedimiento (1-50)",
    "👉 *anexos* — Documentos y recursos",
    "👉 *pregunta* — Búsqueda libre",
    "👉 *registro* — Guardar tus datos"
  ].join("\n"))
```

### 3. Definiciones
```js
const definicionFlow = addKeyword(['definicion', 'definición'])
  .addAnswer("Escribe el término que quieres consultar", { capture: true },
    async (ctx, { flowDynamic }) => {
      const q = ctx.body.toLowerCase().trim()
      const hit = data.definiciones.find(d => d.term.toLowerCase().includes(q))
      if (hit) {
        await flowDynamic(`*${hit.term}:* ${hit.descripcion}`)
      } else {
        await flowDynamic("❌ No encontré ese término.")
      }
    }
  )
```

### 4. Búsqueda libre
```js
const searchFlow = addKeyword(['pregunta', 'buscar', 'consulta'])
  .addAnswer("🔎 Escribe tu pregunta:", { capture: true },
    async (ctx, { flowDynamic }) => {
      const q = ctx.body.toLowerCase()
      const results = docs.filter(d => d.text.toLowerCase().includes(q))
      if (!results.length) {
        await flowDynamic("❌ No encontré nada. Intenta con palabras más simples.")
        return
      }
      const top = results.slice(0, 3)
      for (const r of top) {
        await flowDynamic(`📌 *${r.cat}*\n${r.text}`)
      }
    }
  )
```

### 5. Registro
```js
const registroFlow = addKeyword(['registro', 'registrar'])
  .addAnswer("📝 ¿Cuál es tu *nombre*?", { capture: true }, async (ctx, { state }) => {
    await state.update({ nombre: ctx.body })
  })
  .addAnswer("¿De qué *programa académico* eres?", { capture: true }, async (ctx, { state }) => {
    await state.update({ programa: ctx.body })
  })
  .addAction(async (_, { flowDynamic, state }) => {
    await flowDynamic(`✅ Registro completado.\n👤 Nombre: ${state.get("nombre")}\n🏫 Programa: ${state.get("programa")}`)
  })
```

---

## ⚙️ Cómo se conecta todo
```js
// 1. Cargar datos
const data = JSON.parse(fs.readFileSync('./data/proyectos_estructurado_from_doc.json', 'utf8'))

// 2. Ensamblar flujos
const adapterFlow = createFlow([
  welcomeFlow,
  proyectosFlow,
  objetivoFlow,
  definicionFlow,
  condicionesFlow,
  procedimientoFlow,
  anexosFlow,
  searchFlow,
  registroFlow
])

// 3. Conectar con WhatsApp
const adapterProvider = createProvider(Provider)

// 4. Crear bot
const { handleCtx, httpServer } = await createBot({
  flow: adapterFlow,
  provider: adapterProvider,
  database: new Database(),
})

// 5. Levantar servidor
httpServer(3008)
```

---

## 🚀 Ejecución local
```bash
# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm run dev

# Ejecutar en producción
npm start
```

---

## 🐳 Despliegue con Docker
```bash
docker build -t bot-proyectos .
docker run -p 3008:3008 bot-proyectos
```

---

## 📌 Ejemplo de conversación
```
👤 Usuario: hola
🤖 Bot: Hola, soy Clara 🦉 tu guía en investigaciones.
        Escribe *proyecto* para comenzar.

👤 Usuario: definicion innovación social
🤖 Bot: Innovación social: proceso innovador que busca la transformación social...

👤 Usuario: paso 12
🤖 Bot: Paso 12
📌 Actividad: Remitir el proyecto a pares evaluadores
👤 Responsable: Director de Investigación e Innovación
📄 Producto: Correo generado desde SIGIIP
```

---

## 🎓 Beneficios
✔️ Acceso inmediato a normativa institucional.  
✔️ Conversaciones simples para temas complejos.  
✔️ Automatización de consultas repetitivas.  
✔️ Despliegue rápido con Docker.  
✔️ Integración directa con WhatsApp.  

---

## 📜 Licencia
Este proyecto es de prueba y se distribuye bajo licencia **ISC**.  
