# 🚀 Roadmap de Transformación Tecnológica
## Universe | 17 Marzo 2026

> Transformando una organización de 400 técnicos desde pipelines dispersos hacia madurez DevSecOps de clase mundial

[![DORA](https://img.shields.io/badge/DORA-Low%20→%20High-red)](docs/dora-assessment.md)
[![DevSecOps](https://img.shields.io/badge/DevSecOps-Nivel%202-yellow)](docs/devsecops-assessment.md) 
[![Platform](https://img.shields.io/badge/Platform%20DX-Nivel%201-red)](docs/platform-assessment.md)

## 📊 Estado Actual vs Meta

| KPI | Hoy | Meta 90d | Meta 365d |
|-----|-----|----------|-----------|
| **Deployment Frequency** | < 1/mes | Semanal | Múltiples/día |
| **Lead Time for Changes** | Semanas/meses | 2-3 días | < 4 horas |
| **MTTR** | Sin datos | < 4 horas | < 1 hora |
| **Onboarding time** | Semanas | 3-4 días | < 1 día |

## 🗓️ Roadmap por Horizonte

### ⚡ QUICK WINS — 0 a 30 días
**Objetivo:** Generar momentum y cerrar brechas de mayor riesgo

- [ ] **[T-01](../../issues/1)** Dashboard de métricas DORA  
- [ ] **[T-02](../../issues/2)** Gestión centralizada de secretos

### 🔧 CORTO PLAZO — 31 a 90 días  
**Objetivo:** Establecer fundamentos técnicos y organizacionales

- [ ] **[T-04](../../issues/4)** Migración completa a Azure DevOps
- [ ] **[T-03](../../issues/3)** Golden paths para nuevos servicios

### 🏗️ MEDIANO PLAZO — 91 a 180 días
**Objetivo:** Mejoras estructurales que escalan con el crecimiento

- [ ] **[T-05](../../issues/5)** Automatización completa de deploy
- [ ] **[T-06](../../issues/6)** SLOs y alerting proactivo  
- [ ] **[T-07](../../issues/7)** Self-service de infraestructura

### 🎯 LARGO PLAZO — 181 a 365 días
**Objetivo:** Transformación estratégica y madurez sostenible

- [ ] **[T-08](../../issues/8)** Estandarización toolchain completa
- [ ] **[T-09](../../issues/9)** Scaling equipo DevOps (8→16)

## 📈 Iniciativas Priorizadas

| ID | Iniciativa | Dominios | Valor | Esfuerzo | Riesgo | Score | Estado |
|----|------------|---------|-------|----------|--------|-------|--------|
| T-01 | Dashboard métricas DORA | SRE | 5 | 2 | 1 | 2.50 | 🟡 |
| T-02 | Gestión centralizada secretos | DevSecOps | 5 | 2 | 1 | 2.50 | 🟡 |
| T-03 | Golden paths servicios | Platform DX | 5 | 3 | 1 | 1.67 | ⚪ |
| T-04 | Migración Azure DevOps | DevSecOps, Platform | 5 | 3 | 2 | 1.18 | ⚪ |
| T-05 | Automatización deploy | SRE | 5 | 3 | 2 | 1.18 | ⚪ |

*🟢 Completado • 🟡 En progreso • ⚪ Pendiente*

## 🎯 Próximos Pasos Inmediatos

### Esta Semana
- [ ] Implementar dashboard DORA básico (CTO + 1 DevOps senior, 2-3 días)

### Este Mes  
- [ ] Audit de secretos y Azure Key Vault (AppSec lead + 1 DevOps, 1 semana)

### Este Trimestre
- [ ] Migración Azure DevOps + primer golden path (equipo DevOps completo, 6-8 semanas)

## 📚 Documentación

- [📊 Assessment DevSecOps](docs/devsecops-assessment.md)
- [📈 Assessment SRE/DORA](docs/sre-dora-assessment.md)  
- [⚙️ Assessment Platform DX](docs/platform-dx-assessment.md)
- [🗺️ Roadmap Completo](docs/transformation-roadmap.md)
- [⚠️ Riesgos y Mitigaciones](docs/risks.md)

## 🤝 Contribuir

Este roadmap es un documento vivo. Para proponer cambios o reportar blockers:

1. Crear issue con template correspondiente
2. Etiquetar con el horizonte apropiado (`quick-win`, `corto-plazo`, etc.)
3. Asignar a los responsables correspondientes
4. Actualizar este README cuando se complete una iniciativa

---

**Equipo responsable:** Platform Engineering + DevSecOps + SRE  
**Sponsor ejecutivo:** CTO  
**Próxima revisión:** 30 Marzo 2026