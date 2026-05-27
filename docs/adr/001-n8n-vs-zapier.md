# ADR-001: n8n und Zapier als Automatisierungsplattformen

**Status:** Accepted  
**Datum:** 2025

## Kontext
Healing Humans benötigt Automatisierungsworkflows für CRM, E-Mail, Onboarding und interne Prozesse. Zwei parallele Ansätze werden evaluiert.

## Entscheidung
Beide Plattformen werden parallel eingesetzt: n8n für komplexe, self-hosted Workflows; Zapier für einfache, no-code Integrationen mit Business-Tools.

## Abgewogene Alternativen
- **Make (Integromat):** Ähnlich wie Zapier, aber weniger im Team bekannt
- **Custom Node.js:** Maximale Flexibilität, aber hoher Entwicklungsaufwand
- **Nur Zapier:** Einfacher, aber bei komplexen Workflows teuer und limitiert

## Konsequenzen
**Positiv:**
- n8n: Open-Source, self-hosted, komplexe Logik möglich
- Zapier: Schnelle No-Code-Integration für Business-Apps
- Dual-Ansatz ermöglicht Best-of-Both-Worlds

**Negativ:**
- Zwei Plattformen erhöhen Wartungsaufwand
- Workflow-Logik verteilt sich auf zwei Systeme
