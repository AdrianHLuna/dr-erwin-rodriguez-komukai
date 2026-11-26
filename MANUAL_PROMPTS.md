# Manual de Prompts de Imágenes e Ilustraciones Médicas (AISO v3.1)
## Dr. Erwin Rodríguez Komukai — Urología (Cirugía Laparoscópica y Endourología)
**Ciudad:** Tuxtla Gutiérrez, Chiapas

**Nota de discreción clínica:** el catálogo incluye órganos genitales y padecimientos de alta sensibilidad (próstata, testículo, pene, ITS). Todos los prompts están redactados para verse **clínicos y editoriales, nunca gráficos ni explícitos**: diagramas anatómicos esquemáticos de corte/sección (nunca genitales expuestos de forma realista/fotográfica), instrumental quirúrgico/endoscópico ordenado para procedimientos, y fotografía discreta de consulta/paciente (siempre vestido, nunca desnudo) para síntomas. Cero desnudez, cero primer plano genital realista — usar siempre representación esquemática/educativa tipo libro de texto.

Cada prompt indica entre paréntesis la ruta de archivo a la que corresponde en el sitio (`public/images/...jpg`).

---

## 🤖 PROMPT INICIAL DE CONTEXTO MASTER PARA GEMINI / CHATGPT / MIDJOURNEY

```text
Rol: Experto en generación de imágenes e ilustraciones médicas fotorrealistas de nivel premium para marketing de salud urológica y sitios web de cirugía laparoscópica/endourología de alta gama.
Tono: Preciso, técnico y de autoridad clínica — editorial y confiable, nunca gráfico ni incómodo.
Estilo: Renders 3D anatómicos esquemáticos (riñón, próstata, vejiga, testículo representados de forma educativa/no explícita, nunca genitales reales expuestos) para enfermedades; fotografía clínica editorial de cirujanos urológicos realizando los procedimientos médicos con instrumental y tecnología de vanguardia (con excepciones técnicas: modelos anatómicos 3D, malla, catéter o dispositivos demostrados por el especialista); fotografía discreta de consulta o vida cotidiana (paciente siempre vestido) para síntomas.
Identidad visual OBLIGATORIA (paleta real de marca del doctor): azul-pizarra oscuro (#3F465E) como fondo/tono dominante, teal médico (#70B1B5) como único acento vivo — nunca mezclar con otros acentos saturados.
Restricciones: Cero desnudez o genitales expuestos de forma realista/fotográfica — usar siempre diagramas esquemáticos o encuadres discretos. Cero nombres de medicamentos. Cero logotipos de marcas comerciales. Cero rostros de pacientes reales o reconocibles. Cero texto superpuesto en la imagen. Prohibidos hologramas, neones, HUDs futuristas.
Formato: JPG horizontal de aspecto 16:10 (--ar 16:10 --v 6.0).

Instrucciones generales de color y estilo:
- Lighting: Iluminación de estudio clínica, limpia y fría-cálida balanceada — nunca oscura ni dramática.
- Color Palette: Azul-pizarra (#3F465E), teal médico (#70B1B5), blanco cálido neutro de fondo.
- Composition: Centrada, calmada, encuadre editorial con espacio negativo generoso — nunca gráfica ni invasiva.
- Suffixes: realistic medical CGI or high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
- Negative Prompt: hologram, neon, sci-fi, text, watermark, signature, nudity, exposed genitals, graphic detail, blood, gore, real identifiable patient.

Estas son instrucciones, no hagas imágenes todavía.
```

---

## 🩺 SECCIÓN 1: PROMPTS PARA ENFERMEDADES

### 1. Cáncer de Próstata (`public/images/diseases/cancer-de-prostata.jpg`)
```text
Render 3D anatómico esquemático de un corte transversal de la próstata y vejiga mostrando una zona de densidad irregular, estilo educativo de libro de texto, no explícito.
Lighting: Iluminación de estudio suave y cálida.
Color Palette: Azul-pizarra (#3F465E) contorno, teal (#70B1B5) acento, blanco cálido de fondo.
Composition: Corte pélvico centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, nudity, graphic detail, blood.
```

### 2. Hiperplasia Prostática Benigna (`public/images/diseases/hiperplasia-prostatica-benigna.jpg`)
```text
Render 3D anatómico esquemático de la próstata crecida comprimiendo la uretra, corte sagital educativo, no explícito.
Lighting: Iluminación de estudio limpia.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco cálido de fondo.
Composition: Corte centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, nudity, graphic detail.
```

### 3. Litiasis Renal (`public/images/diseases/litiasis-renal.jpg`)
```text
Render 3D anatómico esquemático del sistema renal (riñón, uréter, vejiga) mostrando un cálculo en el trayecto ureteral, estilo educativo limpio.
Lighting: Iluminación de estudio fría-cálida balanceada.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) resaltando el cálculo, blanco de fondo.
Composition: Diagrama centrado de riñón a vejiga, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, blood, gore.
```

### 4. Infección de Vías Urinarias (`public/images/diseases/infeccion-de-vias-urinarias.jpg`)
```text
Render 3D anatómico esquemático del tracto urinario inferior mostrando inflamación/infección en la vejiga, estilo educativo discreto.
Lighting: Iluminación de estudio limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) tono de alerta suave, blanco de fondo.
Composition: Diagrama centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, graphic detail.
```

### 5. Disfunción Eréctil (`public/images/diseases/disfuncion-erectil.jpg`)
```text
Fotografía editorial discreta de un hombre adulto sentado en consulta médica, expresión pensativa pero tranquila, totalmente vestido, sin ningún elemento gráfico o incómodo.
Lighting: Luz natural suave de consultorio.
Color Palette: Azul-pizarra (#3F465E) en vestuario/ambiente, teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso, composición calmada.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, explicit content, hologram, neon, text, watermark.
```

### 6. Varicocele (`public/images/diseases/varicocele.jpg`)
```text
Render 3D anatómico esquemático del cordón espermático mostrando venas dilatadas, diagrama educativo de corte, no explícito ni fotográfico.
Lighting: Iluminación de estudio limpia.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco de fondo.
Composition: Diagrama centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, nudity, graphic detail.
```

### 7. Prostatitis (`public/images/diseases/prostatitis.jpg`)
```text
Render 3D anatómico esquemático de la próstata inflamada, corte educativo discreto, no explícito.
Lighting: Iluminación de estudio suave.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, blanco de fondo.
Composition: Diagrama centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, nudity, graphic detail.
```

### 8. Fimosis y Parafimosis (`public/images/diseases/fimosis-y-parafimosis.jpg`)
```text
Diagrama médico esquemático educativo tipo libro de texto ilustrando la anatomía del prepucio de forma abstracta/vectorial, nunca fotográfico ni realista, sin ninguna representación explícita.
Lighting: Iluminación de estudio plana, estilo ilustración médica.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), blanco de fondo.
Composition: Diagrama vectorial centrado, espacio negativo generoso.
Suffixes: clean vector medical illustration, flat editorial style --ar 16:10 --v 6.0
Negative Prompt: nudity, explicit content, photorealistic genitals, hologram, text, watermark.
```

### 9. Cáncer de Vejiga (`public/images/diseases/cancer-de-vejiga.jpg`)
```text
Render 3D anatómico esquemático de la vejiga mostrando una lesión en la pared interna, corte educativo discreto.
Lighting: Iluminación de estudio limpia.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco de fondo.
Composition: Corte centrado de vejiga, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, blood, gore.
```

### 10. Infecciones de Transmisión Sexual (ITS) (`public/images/diseases/infecciones-de-transmision-sexual.jpg`)
```text
Fotografía editorial discreta de una pareja joven conversando con un médico en consultorio, ambiente de confianza y privacidad, totalmente vestidos, sin ningún elemento gráfico.
Lighting: Luz natural suave de consultorio.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros cálidos.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, explicit content, hologram, text, watermark.
```

### 11. Vejiga Hiperactiva (`public/images/diseases/vejiga-hiperactiva.jpg`)
```text
Render 3D anatómico esquemático de la vejiga con contracciones musculares resaltadas, diagrama educativo, no explícito.
Lighting: Iluminación de estudio limpia.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco de fondo.
Composition: Diagrama centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, graphic detail.
```

### 12. Cáncer de Riñón (`public/images/diseases/cancer-de-rinon.jpg`)
```text
Render 3D anatómico esquemático del riñón mostrando una masa localizada, corte educativo discreto.
Lighting: Iluminación de estudio suave y cálida.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco de fondo.
Composition: Corte renal centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, blood, gore.
```

### 13. Estenosis Uretral (`public/images/diseases/estenosis-uretral.jpg`)
```text
Render 3D anatómico esquemático de la uretra mostrando un segmento estrechado por tejido cicatricial, diagrama educativo de corte, no explícito.
Lighting: Iluminación de estudio limpia.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco de fondo.
Composition: Diagrama centrado, espacio negativo generoso.
Suffixes: realistic medical CGI, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: hologram, neon, text, watermark, nudity, graphic detail.
```

### 14. Cáncer de Testículo (`public/images/diseases/cancer-de-testiculo.jpg`)
```text
Diagrama médico esquemático educativo tipo libro de texto del testículo mostrando una masa localizada, estilo vectorial/ilustrado, nunca fotográfico ni explícito.
Lighting: Iluminación de estudio plana, estilo ilustración médica.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco de fondo.
Composition: Diagrama vectorial centrado, espacio negativo generoso.
Suffixes: clean vector medical illustration, flat editorial style --ar 16:10 --v 6.0
Negative Prompt: nudity, explicit content, photorealistic genitals, hologram, text, watermark.
```

### 15. Enfermedad de Peyronie (`public/images/diseases/enfermedad-de-peyronie.jpg`)
```text
Diagrama médico esquemático educativo tipo libro de texto ilustrando tejido fibroso/placa de forma abstracta y vectorial, nunca fotográfico, sin representación explícita de genitales.
Lighting: Iluminación de estudio plana, estilo ilustración médica.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), blanco de fondo.
Composition: Diagrama vectorial centrado, espacio negativo generoso.
Suffixes: clean vector medical illustration, flat editorial style --ar 16:10 --v 6.0
Negative Prompt: nudity, explicit content, photorealistic genitals, hologram, text, watermark.
```

---

## ⚕️ SECCIÓN 2: PROMPTS PARA SERVICIOS

### 1. Cirugía para Cáncer de Próstata y Riñón (`public/images/services/cirugia-cancer-prostata-y-rinon.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo especialista y su equipo quirúrgico realizando una cirugía oncológica urológica (próstata y riñón) en quirófano de alta tecnología, operando con instrumental laparoscópico de precisión frente a monitores quirúrgicos, ambiente estéril, concentración profesional.
Lighting: Luz quirúrgica focal fría y limpia sobre el campo operatorio, iluminación ambiental de quirófano en tonos azules.
Color Palette: Azul quirúrgico (#3F465E), teal clínico (#70B1B5), batas quirúrgicas estériles y acero neutro.
Composition: Cirujano urólogo en acción en plano medio, ángulo profesional, profundidad de campo con fondo sutilmente desenfocado.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, gory details, raw flesh, graphic incisions, exposed genitals, hologram, text, watermark.
```

### 2. Resección Transuretral de Próstata y HOLEP (`public/images/services/reseccion-transuretral-de-prostata.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo realizando el procedimiento de resección transuretral de próstata (RTU-P) con equipo resectoscopio endoscópico y monitor quirúrgico en quirófano estéril moderno.
Lighting: Luz de quirófano fría-limpia con pantallas médicas iluminadas.
Color Palette: Azul-pizarra (#3F465E), teal clínico (#70B1B5), batas estériles y acero quirúrgico neutro.
Composition: Cirujano en plano medio concentrado en el procedimiento endoscópico, espacio negativo generoso.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, nudity, graphic incisions, hologram, text, watermark.
```

### 3. Litotripsia (`public/images/services/litotripsia-extracorporea.jpg`)
```text
Fotografía clínica editorial de un médico especialista urólogo realizando el procedimiento de litotripsia extracorpórea por ondas de choque, operando la consola de control y el generador de ondas en sala de procedimientos moderna.
Lighting: Luz clínica limpia y profesional.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), blancos y grises tecnológicos neutros.
Composition: Médico urólogo junto a la consola y equipo de litotripsia en plano medio, espacio negativo generoso.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: exposed patient, nudity, hologram, text, watermark.
```

### 4. Ureteroscopia con Láser (`public/images/services/ureteroscopia-con-laser.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo realizando una ureteroscopia flexible con fibra láser, guiado por pantalla de visualización endoscópica en quirófano de alta tecnología.
Lighting: Luz de quirófano fría-limpia, resplandor suave de la pantalla quirúrgica.
Color Palette: Azul-pizarra (#3F465E), teal clínico (#70B1B5), acero neutro.
Composition: Cirujano urólogo manipulando el ureteroscopio con precisión, plano medio profesional.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, graphic incision, exposed patient, hologram, text, watermark.
```

### 5. Circuncisión (`public/images/services/circuncision.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo con guantes y bata estéril realizando con instrumental de precisión un procedimiento quirúrgico urológico ambulatorio en quirófano limpio, encuadre cerrado sobre las manos y el instrumental sin mostrar paciente ni anatomía íntima.
Lighting: Luz clínica focal limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), campos quirúrgicos estériles azules.
Composition: Enfoque en manos enguantadas del cirujano e instrumental estéril, encuadre sumamente discreto y profesional.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: nudity, exposed genitals, blood, graphic wounds, hologram, text, watermark.
```

### 6. Varicocelectomía (`public/images/services/varicocelectomia.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo realizando una varicocelectomía microquirúrgica utilizando un microscopio quirúrgico de alta resolución en quirófano estéril moderno.
Lighting: Luz focal del microscopio quirúrgico y ambiental de quirófano fría-limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), batas estériles y acabados metálicos.
Composition: Cirujano observando a través del microscopio quirúrgico en plano medio, postura profesional y técnica.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, nudity, exposed genitalia, graphic incision, hologram, text, watermark.
```

### 7. Biopsia de Próstata (`public/images/services/biopsia-de-prostata.jpg`)
```text
Fotografía clínica editorial de un médico urólogo realizando una biopsia prostática guiada por ultrasonido en tiempo real en sala de procedimientos clínicos, mirando la pantalla diagnóstica estéril.
Lighting: Luz clínica profesional fría-limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), batas y equipo blanco/acero.
Composition: Médico urólogo en plano medio operando el sistema ecográfico de precisión, encuadre clínico respetuoso.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, nudity, exposed patient, graphic detail, hologram, text, watermark.
```

### 8. Vasectomía (`public/images/services/vasectomia.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo realizando el procedimiento de vasectomía sin bisturí con pinzas microquirúrgicas de precisión en sala de cirugía menor estéril y moderna, encuadre técnico centrado en la técnica y las manos del cirujano.
Lighting: Luz médica focal limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), campos estériles y guantes quirúrgicos.
Composition: Manos del cirujano con instrumental especializado y rostro concentrado, encuadre discreto sin mostrar zonas anatómicas íntimas.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: nudity, exposed genitalia, blood, graphic cuts, hologram, text, watermark.
```

### 9. Cistoscopia (`public/images/services/cistoscopia.jpg`)
```text
Fotografía clínica editorial de un médico urólogo realizando un examen de cistoscopia diagnóstica con videocistoscopio flexible y monitor médico de alta definición en sala estéril.
Lighting: Luz clínica fría-limpia, resplandor sutil del monitor de video.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), blancos y tonos médicos neutros.
Composition: Doctor urólogo en plano medio sosteniendo el cistoscopio y evaluando el monitor, ambiente profesional y pulcro.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: exposed patient, nudity, blood, hologram, text, watermark.
```

### 10. RTU de Tumor Vesical (`public/images/services/reseccion-transuretral-de-tumor-vesical.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo realizando una resección transuretral de tumor vesical (RTU-V) con resector bipolar y monitor quirúrgico en quirófano de alta tecnología.
Lighting: Luz de quirófano fría-limpia con pantallas quirúrgicas nítidas.
Color Palette: Azul-pizarra (#3F465E), teal clínico (#70B1B5), batas quirúrgicas estériles.
Composition: Cirujano en plano medio concentrado en el procedimiento endoscópico frente a los monitores quirúrgicos.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, graphic surgery, exposed body, hologram, text, watermark.
```

### 11. Nefrectomía (`public/images/services/nefrectomia.jpg`)
```text
Fotografía clínica editorial de un equipo de cirujanos urólogos realizando una nefrectomía laparoscópica mínimamente invasiva con torre de laparoscopía y trocares de alta precisión en quirófano moderno.
Lighting: Luz quirúrgica fría-limpia y monitores de laparoscopía en ambiente controlado.
Color Palette: Azul-pizarra (#3F465E), teal clínico (#70B1B5), batas estériles y acero quirúrgico.
Composition: Cirujanos operando las pinzas laparoscópicas con vista a los monitores en plano medio.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, open incision, raw flesh, exposed organs, hologram, text, watermark.
```

### 12. Hidrocelectomía (`public/images/services/hidrocelectomia.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo con vestimenta quirúrgica completa realizando un procedimiento de hidrocelectomía con instrumental delicado en quirófano ambulatorio estéril, toma enfocada en la pericia quirúrgica del doctor y el instrumental estéril.
Lighting: Luz de lámpara cialítica focalizada limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), campos quirúrgicos azules y guantes estériles.
Composition: Plano medio del cirujano concentrado en su labor, encuadre sobrio y discreto sin mostrar partes íntimas del paciente.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: nudity, exposed genitalia, blood, graphic incisions, hologram, text, watermark.
```

### 13. Orquidopexia (`public/images/services/orquidopexia.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo realizando una orquidopexia con instrumental microquirúrgico pediátrico/adulto en quirófano estéril, concentración profesional del equipo quirúrgico en entorno clínico seguro.
Lighting: Luz cialítica de quirófano fría-limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), batas quirúrgicas estériles y acero neutro.
Composition: Cirujano en acción en plano medio, encuadre completamente respetuoso y profesional sin exposición de paciente.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: nudity, exposed patient, blood, graphic surgery, hologram, text, watermark.
```

### 14. Colocación de Catéter Doble J (`public/images/services/colocacion-de-cateter-doble-j.jpg`)
```text
Fotografía clínica editorial de un catéter ureteral doble J real flexible sobre charola quirúrgica estéril junto a instrumental endoscópico urológico, enfoque técnico macro en quirófano moderno y limpio.
Lighting: Luz clínica limpia y nítida.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), acero quirúrgico neutro.
Composition: Catéter urológico e instrumental centrados, ángulo cenital o 45 grados, espacio negativo generoso.
Suffixes: high-fidelity clinical photography, 8k, macro detail, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, surgery in progress, exposed patient, hologram, text, watermark.
```

### 15. Cirugía de Incontinencia (`public/images/services/cirugia-de-incontinencia.jpg`)
```text
Fotografía clínica editorial de una malla suburetral quirúrgica estéril (sling mesh) y su instrumental de fijación colocados sobre charola estéril en quirófano urológico moderno, enfoque técnico en el implante de soporte.
Lighting: Luz de quirófano fría-limpia.
Color Palette: Azul-pizarra (#3F465E) y teal (#70B1B5), campos estériles y acero neutro.
Composition: Malla quirúrgica e instrumental de soporte centrados, presentación pulcra y profesional.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, exposed patient, nudity, graphic detail, hologram, text, watermark.
```

### 16. Nefrolitotomía Percutánea (`public/images/services/nefrolitotomia-percutanea.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo realizando una nefrolitotomía percutánea guiado por nefroscopio rígido y pantalla fluoroscópica en quirófano moderno especializado en endourología.
Lighting: Luz de quirófano fría-limpia con pantallas diagnósticas activas.
Color Palette: Azul-pizarra (#3F465E), teal clínico (#70B1B5), batas de protección y acero neutro.
Composition: Cirujano urólogo operando el nefroscopio en plano medio con concentración técnica, ambiente clínico estéril.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: blood, graphic incision, exposed patient, hologram, text, watermark.
```

### 17. Implante de Prótesis de Pene (`public/images/services/implante-de-protesis-de-pene.jpg`)
```text
Fotografía clínica editorial en plano medio del Dr. Erwin Rodríguez Komukai (médico cirujano urólogo hispano de unos 35 años, complexión atlética, cabello corto oscuro peinado pulcramente, rostro afeitado con expresión empática y profesional de confianza, con filipina médica y guantes estériles) sosteniendo y explicando con ambas manos una prótesis de pene inflable/hidráulica médica de 3 componentes (cilindros de silicona médica blanca translúcida y bomba de activación), en consultorio urológico moderno con sutil fondo desenfocado en tonos azul-pizarra y teal, sin ningún paciente ni anatomía expuesta, enfoque respetuoso y científico.
Lighting: Luz clínica suave y limpia resaltando al doctor y el dispositivo médico.
Color Palette: Azul-pizarra (#3F465E), teal médico (#70B1B5), filipina quirúrgica y tonos neutros de consultorio.
Composition: Plano medio del doctor sosteniendo la prótesis a la altura del pecho, rostro claramente visible y reconocible, mirada profesional y cálida, dispositivo médico nítido en sus manos enguantadas.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: nudity, exposed genitals, real anatomy, blood, graphic details, erotic, hologram, text, watermark.
```

### 18. Ultrasonido de Rastreo (`public/images/services/ultrasonido-de-rastreo.jpg`)
```text
Fotografía clínica editorial de un médico urólogo realizando un estudio de ultrasonido urológico de rastreo con transductor ecográfico en consultorio médico limpio y moderno, pantalla mostrando imagen ecográfica abstracta.
Lighting: Luz clínica cálida-fría balanceada de consultorio.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), blancos neutros y bata médica.
Composition: Doctor urólogo en plano medio sosteniendo el transductor con profesionalismo, encuadre respetuoso y claro.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: exposed patient, identifiable personal data, hologram, text, watermark.
```

### 19. Prostatectomía Radical (`public/images/services/prostatectomia-radical.jpg`)
```text
Fotografía médica editorial de un modelo anatómico clínico tridimensional hiperrealista de la próstata masculina, vejiga y uretra sobre una elegante base médica en el escritorio de un consultorio urológico moderno, enfoque nítido y educativo en la glándula prostática, diseño anatómico limpio y profesional.
Lighting: Iluminación de estudio médica suave, limpia y difusa.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) y tonos anatómicos sobrios, fondo de consultorio moderno neutro.
Composition: Modelo anatómico de la próstata en primer plano centrado, profundidad de campo suave con fondo desenfocado, espacio negativo generoso.
Suffixes: realistic medical CGI or high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: surgery in progress, blood, visceral gore, real raw flesh, open body incisions, nudity, hologram, text, watermark.
```

### 20. Eliminación de Verrugas Genitales (`public/images/services/eliminacion-de-verrugas-genitales.jpg`)
```text
Fotografía clínica editorial de un médico urólogo realizando con técnica de precisión un procedimiento de eliminación de lesiones dermatológicas en sala de procedimientos menores estéril, utilizando instrumental especializado y equipo de electrocauterio / criocirugía médica de alta precisión, encuadre cerrado sobre las manos enguantadas del especialista e instrumental sobre campos clínicos limpios sin paciente visible ni anatomía íntima.
Lighting: Luz clínica focal limpia sobre el área de trabajo.
Color Palette: Azul-pizarra (#3F465E), teal clínico (#70B1B5), guantes estériles y acabados médicos neutros.
Composition: Enfoque cerrado sobre las manos del médico y el equipo de precisión, encuadre sumamente discreto, respetuoso y profesional.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: nudity, exposed genitals, blood, graphic lesions, raw skin, open cuts, hologram, text, watermark.
```

### 21. Frenilectomía (`public/images/services/frenilectomia.jpg`)
```text
Fotografía clínica editorial de un cirujano urólogo en sala de cirugía menor estéril realizando un procedimiento ambulatorio urológico de precisión con instrumental microquirúrgico delicado y suturas finas sobre campo quirúrgico estéril azul, toma concentrada en la técnica quirúrgica y destreza de las manos con guantes estériles, encuadre completamente respetuoso y pulcro sin exposición de partes íntimas.
Lighting: Luz quirúrgica focal fría y limpia.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5), campos quirúrgicos azules estériles y acero quirúrgico.
Composition: Plano cerrado en manos del cirujano con pinzas microquirúrgicas de precisión, encuadre médico sobrio y profesional.
Suffixes: high-fidelity clinical photography, 8k, photorealistic textures, soft editorial grade --ar 16:10 --v 6.0
Negative Prompt: nudity, exposed genitalia, blood, graphic incisions, raw flesh, gore, hologram, text, watermark.
```

---

## 🩹 SECCIÓN 3: PROMPTS PARA SÍNTOMAS

### 1. Dolor al Orinar (`public/images/symptoms/dolor-al-orinar.jpg`)
```text
Fotografía editorial discreta de un hombre adulto sosteniendo levemente la zona abdominal baja con gesto de incomodidad, completamente vestido, en ambiente doméstico cálido.
Lighting: Luz natural suave.
Color Palette: Azul-pizarra (#3F465E) en vestuario, teal (#70B1B5) de acento, tonos neutros cálidos.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, graphic detail, hologram, text, watermark.
```

### 2. Sangre en la Orina (`public/images/symptoms/sangre-en-la-orina.jpg`)
```text
Fotografía editorial discreta de un hombre adulto con expresión de preocupación leve conversando con su médico en consultorio, totalmente vestido.
Lighting: Luz natural suave de consultorio.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: blood visible, graphic detail, hologram, text, watermark.
```

### 3. Dificultad para Orinar (`public/images/symptoms/dificultad-para-orinar.jpg`)
```text
Fotografía editorial discreta de un hombre adulto mayor sentado con gesto reflexivo en sala de espera médica, completamente vestido.
Lighting: Luz natural suave.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros cálidos.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, graphic detail, hologram, text, watermark.
```

### 4. Dolor Testicular (`public/images/symptoms/dolor-testicular.jpg`)
```text
Fotografía editorial discreta de un hombre joven adulto con gesto de malestar leve en la zona abdominal baja, completamente vestido, sin ninguna referencia anatómica explícita.
Lighting: Luz natural suave.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, graphic detail, hologram, text, watermark.
```

### 5. Incontinencia Urinaria (`public/images/symptoms/incontinencia-urinaria.jpg`)
```text
Fotografía editorial discreta y digna de un hombre adulto mayor en una caminata al aire libre, activo y tranquilo, sin ningún elemento estigmatizante.
Lighting: Luz natural de día, cálida.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros naturales.
Composition: Plano medio en exteriores, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: stigmatizing imagery, hologram, text, watermark.
```

### 6. Problemas de Erección (`public/images/symptoms/problemas-de-ereccion.jpg`)
```text
Fotografía editorial discreta de un hombre adulto pensativo mirando por una ventana, ambiente doméstico tranquilo, totalmente vestido.
Lighting: Luz natural suave.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros cálidos.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, explicit content, hologram, text, watermark.
```

### 7. Polaquiuria (`public/images/symptoms/polaquiuria.jpg`)
```text
Fotografía editorial discreta de un hombre adulto revisando su reloj con gesto de ligera impaciencia en un entorno de oficina, completamente vestido.
Lighting: Luz natural de oficina.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: hologram, text, watermark, graphic detail.
```

### 8. Nocturia (`public/images/symptoms/nocturia.jpg`)
```text
Fotografía editorial discreta de un hombre adulto mayor despierto sentado al borde de la cama por la noche, ambiente doméstico cálido y tenue.
Lighting: Luz cálida tenue nocturna, suave.
Color Palette: Azul-pizarra (#3F465E) dominante, teal (#70B1B5) de acento sutil.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: hologram, text, watermark, dark/moody horror tone.
```

### 9. Urgencia Urinaria (`public/images/symptoms/urgencia-urinaria.jpg`)
```text
Fotografía editorial discreta de un hombre adulto caminando con paso apresurado pero digno en un espacio público, totalmente vestido.
Lighting: Luz natural de día.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: hologram, text, watermark, stigmatizing imagery.
```

### 10. Cólico Nefrítico (`public/images/symptoms/colico-nefritico.jpg`)
```text
Fotografía editorial discreta de un hombre adulto sosteniendo su costado/espalda baja con gesto de dolor agudo, completamente vestido, en ambiente clínico de urgencias.
Lighting: Luz clínica suave.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: graphic distress, hologram, text, watermark.
```

### 11. Eyaculación Precoz o Dolorosa (`public/images/symptoms/eyaculacion-precoz-o-dolorosa.jpg`)
```text
Fotografía editorial discreta de una pareja adulta conversando con calidez en ambiente doméstico íntimo pero no explícito, totalmente vestidos.
Lighting: Luz natural cálida.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros cálidos.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, explicit content, hologram, text, watermark.
```

### 12. Retención Urinaria Aguda (`public/images/symptoms/retencion-urinaria-aguda.jpg`)
```text
Fotografía editorial discreta de un hombre adulto con gesto de malestar notorio sentado en sala de urgencias, completamente vestido, ambiente clínico limpio.
Lighting: Luz clínica suave.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: graphic distress, hologram, text, watermark.
```

### 13. Secreción Uretral (`public/images/symptoms/secrecion-uretral.jpg`)
```text
Fotografía editorial discreta de un hombre adulto conversando en privado y con confianza con su médico en consultorio, totalmente vestido.
Lighting: Luz natural suave de consultorio.
Color Palette: Azul-pizarra (#3F465E), teal (#70B1B5) de acento, tonos neutros.
Composition: Plano medio, espacio negativo generoso.
Suffixes: warm editorial photography, 8k, gentle tones --ar 16:10 --v 6.0
Negative Prompt: nudity, graphic detail, hologram, text, watermark.
```
ci