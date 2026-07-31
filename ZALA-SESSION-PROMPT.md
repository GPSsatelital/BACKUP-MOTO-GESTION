# ZALA — Zero-cost Autonomous Local Agent
## Prompt para retomar en la siguiente sesión

---

**ESTADO ACTUAL (31 jul 2026):**
- ✅ Decisión tomada: usar 2 PCs (Lenovo M700 helper + PC brain nuevo con GPU)
- ✅ Arquitectura definida: Ollama (Qwen2.5-Coder) + n8n + ChromaDB + Tailscale
- ✅ Caso de negocio claro: 40-50 min/día de productividad en MotoGestión
- 🔲 Pendiente: lista de compra PC brain (RTX 4060/4070, ~$400-500)
- 🔲 Pendiente: instalación y configuración de software

---

**CONTEXTO:**
ZALA es un asistente de IA personal que corre 100% en hardware local (sin nube, sin Anthropic). El usuario gestiona MotoGestión (alquiler de motos en Cartagena) y quiere que ZALA automatice reportes, cobros, documentos, recordatorios, inventarios y ejecute planes sin intervención manual.

**Hardware decidido:**
- **PC 1 (Lenovo M700 SFF):** MotoGestión UI + navegación normal, sin GPU (responsivo)
- **PC 2 (Brain nuevo):** Ollama + n8n + ChromaDB + APIs, con GPU RTX 4060/4070 (12-16GB VRAM)
- **Red:** Tailscale privada entre los 2 PCs y celular del usuario
- **Celular:** Acceso remoto a ZALA + push notifications para decisiones Tier 2

---

**PRÓXIMOS PASOS (en orden):**

### Fase 1: Hardware y Red (esta sesión)
1. Crear lista de compra exacta para PC brain (CPU, RAM, GPU, PSU, case SFF)
   - Presupuesto: ~$400-500 USD
   - Foco: RTX 4060 (12GB) o 4070 (12GB) vs 4070 SUPER (12GB)
2. Instalar Tailscale en ambos PCs
   - Crear VPN privada entre Lenovo + brain + celular
   - Verificar latencia y throughput

### Fase 2: Software Base (próxima sesión)
1. PC brain: Ollama con Qwen2.5-Coder 32B (o Llama 3.1 70B según VRAM)
   - Benchmark: tiempo de respuesta con GPU vs CPU
2. PC brain: n8n self-hosted (orquestación de workflows)
3. PC brain: ChromaDB (base de conocimiento vectorizada)
4. Lenovo: cliente REST que consulta el brain
5. Celular: Tailscale client + app de notificaciones

### Fase 3: Integración MotoGestión
1. RAG: indexar CLAUDE.md + históricos de contratos/clientes/motos
2. APIs del brain que Lenovo consulta:
   - `POST /generar-documento` (contrato, pagaré, recibo)
   - `POST /analizar-cliente` (perfil, riesgo, recomendaciones)
   - `POST /prediccion-mora` (quién pagará/morará esta semana)
   - `POST /generar-reporte` (cartera, cobros, liquidaciones, etc.)
3. WebSocket para resultados en tiempo real
4. Integración WhatsApp (Evolution API / Baileys)

### Fase 4: Seguridad y Autonomía
1. Tier 1 (auto-ejecuta): lectura, reportes, análisis, recordatorios
2. Tier 2 (requiere tu OK vía push): crear deuda, cambiar estado cliente, ejecutar recolección
3. Verificación: foto + GPS + timestamp + digital fingerprint
4. Historial de auditoría local (quién hizo qué, cuándo, por qué)

### Fase 5: Entrenar ZALA en MotoGestión
1. Historial de 44 contratos Pradera (comportamiento real)
2. Patrones de mora por cliente/grupo
3. Reglas de negocio (base inicial, prorrateo, convenios, multas)
4. Optimización del prompt system para que hable como tú

---

**DECISIONES YA TOMADAS (no revisar):**
- 2 PCs > 1 PC ultrapotente (redundancia + coste + UX)
- Qwen2.5-Coder 32B > Llama 3.1 (mejor código, menos VRAM)
- n8n > Make/Zapier (local + barato + control)
- ChromaDB > Qdrant (más ligero, SQLite backend)
- Tailscale > OpenVPN (simplemente funciona, secure by default)

---

**REFERENCIAS IMPORTANTES:**
- CLAUDE.md: Reglas de negocio de MotoGestión (tablas, fórmulas, flujos)
- Estado de datos: 52 motos, 44 contratos Pradera, ~300 clientes totales
- Presupuesto diario en tokens (si se usa Claude remoto): ~$5-10/día si la integración falla y necesita rescate

---

**INSTRUCCIÓN PARA LA SIGUIENTE SESIÓN:**

> Retomamos ZALA (asistente local privado). Estamos en Fase 1 (hardware). El usuario necesita:
> 1. Lista de compra exacta para PC brain RTX 4060/4070 (~$400-500)
> 2. Especificaciones optimizadas para Ollama + n8n
> 3. Diagrama de red Tailscale entre 2 PCs + celular
> 4. Paso a paso de instalación software (Ollama → n8n → ChromaDB)
> 
> El usuario es de Cartagena, Colombia. MotoGestión es su negocio real. ZALA debe ser su "Jarvis" — hacer todo lo que pida, con seguridad local 100%, sin datos a la nube, sin Anthropic viendo nada.
> 
> Próxima decisión: ¿RTX 4060 (12GB, $200-250) vs RTX 4070 (12GB, $350-400)? El usuario quiere claridad en trade-off de rendimiento y ROI.

---

**LIMPIAR DESPUÉS:**
- [ ] Eliminar esta sesión del chat de Claude (web/app)
- [ ] Confirmar que ZALA-SESSION-PROMPT.md quedó guardado en el repo
- ✅ No hay código en git que limpiar (todo fue planificación)
- ✅ CLAUDE.md solo tiene MotoGestión, no ZALA (separado intencionalmente)
