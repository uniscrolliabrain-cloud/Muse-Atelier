# Cinematic Luxury Hotel V1
Ejemplo: elegancia sin ostentación, ritmo pausado e inmersivo, exclusividad, luz natural cálida, cámara controlada, transiciones motivadas por composición.
Moodboard: arquitectura hotelera minimalista con luz dorada; piscina infinita frente al océano; detalle de lino y cortinas iluminadas; interior elegante con claroscuro.
Componentes: CROMAs, moodboards, patterns, Slow prompts, JEV policy, SOPs, audio kit, color kit.
Gramática de cuatro planos: 01 contextualizar (gran plano general hotel costero); 02 introducir (travelling por corredor); 03 sensibilizar (macro de textura de lino); 04 revelar (terraza panorámica al atardecer). Reutilizable en hoteles, viviendas, restaurantes, automóviles y productos premium.
Contrato ilustrativo:
```yaml
id: cinematic.luxury-hotel
version: 1.0.0
intent:
  emotion: serenity
  perception: exclusivity
  narrative: immersive
knowledge:
  cromas: []
  patterns: []
  moodboards: []
  negative_examples: []
criteria:
  visual_coherence: 0.20
  narrative_rhythm: 0.20
  composition: 0.15
  lighting: 0.15
  sound_design: 0.15
  brand_alignment: 0.15
execution:
  slow_prompt_ref: director-luxury-v1
  jev_policy_ref: luxury-quality-v1
  sop_ref: hotel-commercial-v1
  minimum_score: 0.85
  max_iterations: 3
```
Pesos y umbrales ilustrativos, calibrar con producciones reales.