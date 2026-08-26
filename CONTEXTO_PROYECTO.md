# Contexto del Proyecto — ERP Grupo Emtrai

## Decisiones de arquitectura
- Monolito modular: FastAPI + Next.js + Supabase + DigitalOcean
- Dev en WSL2 + Docker Desktop, Cursor Pro para codear
- IA solo donde se necesita (no reemplazar herramientas existentes)

## Decisiones de negocio / director
- Reporte de avance: texto libre "a mano" (no código estructurado), muy dinámico y operativo
- Meta: residente sube directo a la plataforma (sin intermediaria)
- Si la IA no identifica un concepto, debe cuestionar como experto, no solo marcar pendiente

## Decisiones de IA / modelos
- (pendiente: qué modelo/API definitivo — probando con Gemini free tier)

## Pendientes / próximos pasos
- Esquema de tablas en Supabase
- Prompt del agente conversacional de reportes
