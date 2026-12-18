# Graph Report - 2627-SI-Castillo-Jaime  (2026-12-17)

## Corpus Check
- Corpus is ~4,774 words - fits in a single context window. You may not need a graph.

## Summary
- 32 nodes · 48 edges · 5 communities
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 6 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Fundamentos y riesgos
- Redes, tráfico y propuesta final
- Proyecto y metodología
- Seguridad web
- Seguridad de bases de datos

## God Nodes (most connected - your core abstractions)
1. `Entrega 4: redes LAN/Wi-Fi y propuesta final` - 12 edges
2. `Guía de prácticas UEA de seguridad informática` - 10 edges
3. `Entrega 1: fundamentos y riesgos` - 8 edges
4. `Entrega 2: seguridad web` - 6 edges
5. `Entrega 3: seguridad en bases de datos` - 6 edges
6. `Proyecto de práctica de seguridad informática` - 5 edges
7. `Cuatro entregas parciales e incrementales` - 5 edges
8. `Matriz y priorización de riesgos` - 5 edges
9. `Entornos controlados y autorizados` - 2 edges
10. `1. Caracterización del entorno y activos de información` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Proyecto de práctica de seguridad informática` --references--> `Guía de prácticas UEA de seguridad informática`  [EXTRACTED]
  README.md → recursos/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Entrega 1: fundamentos y riesgos` --references--> `1. Caracterización del entorno y activos de información`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → recursos/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Entrega 1: fundamentos y riesgos` --references--> `2. Fundamentos, modelos y estándares de seguridad`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → recursos/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Entrega 1: fundamentos y riesgos` --references--> `3. Gestión del riesgo, amenazas y vulnerabilidades`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → recursos/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Entrega 2: seguridad web` --references--> `4. Seguridad para sistemas web`  [EXTRACTED]
  entregas/entrega-02-seguridad-web/README.md → recursos/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf

## Hyperedges (group relationships)
- **Bloques que componen la práctica integral** — recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_1_caracterizacion_del_entorno_y_activos_de_informacion, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_2_fundamentos_modelos_y_estandares_de_seguridad, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_3_gestion_del_riesgo_amenazas_y_vulnerabilidades, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_4_seguridad_para_sistemas_web, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_5_seguridad_en_bases_de_datos, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_6_seguridad_en_redes_lan_e_inalambricas, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_7_analisis_de_trafico_y_monitoreo, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_8_propuesta_integral_de_seguridad_informatica, recursos_guia_practica_uea_l_ufpti_015_1_seguridad_informatica_9_presentacion_final_del_proyecto [EXTRACTED 1.00]

## Communities (5 total, 0 thin omitted)

### Community 0 - "Fundamentos y riesgos"
Cohesion: 0.25
Nodes (1): Entrega 1: fundamentos y riesgos

### Community 1 - "Redes, tráfico y propuesta final"
Cohesion: 0.36
Nodes (2): Entrega 4: redes LAN/Wi-Fi y propuesta final, Guía de prácticas UEA de seguridad informática

### Community 2 - "Proyecto y metodología"
Cohesion: 0.33
Nodes (2): Graphify como memoria de proyecto para Copilot Chat, Proyecto de práctica de seguridad informática

### Community 3 - "Seguridad web"
Cohesion: 0.40
Nodes (1): Entrega 2: seguridad web

### Community 4 - "Seguridad de bases de datos"
Cohesion: 0.50
Nodes (1): Entrega 3: seguridad en bases de datos

## Knowledge Gaps
- **1 isolated node(s):** `Graphify como memoria de proyecto para Copilot Chat`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 9 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Entrega 4: redes LAN/Wi-Fi y propuesta final` connect `Redes, tráfico y propuesta final` to `Fundamentos y riesgos`, `Proyecto y metodología`, `Seguridad web`, `Seguridad de bases de datos`?**
  _High betweenness centrality (0.410) - this node is a cross-community bridge._
- **What connects `Graphify como memoria de proyecto para Copilot Chat` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Entrega 1: fundamentos y riesgos` connect `Fundamentos y riesgos` to `Redes, tráfico y propuesta final`, `Proyecto y metodología`?**
  _High betweenness centrality (0.221) - this node is a cross-community bridge._
- **Why does `Entrega 2: seguridad web` connect `Seguridad web` to `Redes, tráfico y propuesta final`, `Proyecto y metodología`?**
  _High betweenness centrality (0.189) - this node is a cross-community bridge._