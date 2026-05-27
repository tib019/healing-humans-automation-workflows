# Projektscope — Healing Humans Automation Workflows

## Problem
Healing Humans Coaches verbringen Zeit mit repetitiven manuellen Aufgaben: Onboarding neuer Kunden, Follow-up E-Mails, CRM-Updates und interne Benachrichtigungen.

## Lösung
Automatisierte Workflows mit n8n und Zapier für die wichtigsten Geschäftsprozesse bei Healing Humans.

## In Scope
- n8n-Workflows (`n8n/`): Komplexe Automatisierungen, self-hosted
- Zapier-Workflows (`zapier/`): Einfache No-Code-Integrationen
- CRM-Automatisierung (Close.io)
- E-Mail-Automatisierung (Onboarding, Follow-ups)
- Interne Benachrichtigungen (Slack o.ä.)

## Out of Scope
- Entwicklung eigener Automatisierungs-Software
- Zahlungsabwicklungs-Automatisierungen
- KI-gestützte Automatisierungen (eigenes Repo: healing-humans-close-ai)

## Verzeichnisstruktur
```
healing-humans-automation-workflows/
├── n8n/     # n8n Workflow-Definitionen (.json)
└── zapier/  # Zapier Workflow-Dokumentationen
```

## Technologie-Stack
| Plattform | Einsatz |
|-----------|--------|
| n8n | Komplexe Workflows, Self-hosted |
| Zapier | Einfache Integrationen, Cloud |
| Close.io | CRM-Ziel |
| Weitere Dienste | Slack, E-Mail, Kalender etc. |
