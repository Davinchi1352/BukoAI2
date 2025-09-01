# PROMPT OPTIMIZADO PARA CLAUDE CODE - VERSIÓN FINAL Y DEFINITIVA COMPLETA

## NOTA IMPORTANTE PARA EL DESARROLLO
**Todos los códigos Python, estructuras de datos, prompts y ejemplos técnicos mostrados en este documento son GUÍAS DE TRABAJO y REFERENCIAS CONCEPTUALES, no implementaciones obligatorias. Se proporcionan para ilustrar la funcionalidad deseada y servir como punto de partida, pero NO limitan la creatividad, innovación ni las decisiones técnicas del desarrollador. Se espera y se alienta la implementación de soluciones más elegantes, eficientes o innovadoras que cumplan con los objetivos funcionales descritos. La prioridad es lograr los resultados funcionales especificados, no replicar exactamente los ejemplos de código.**

## Contexto del Proyecto
Desarrolla una solución SaaS llamada "BUKO AI" para generación automatizada de ebooks usando Claude AI Sonnet 4. La plataforma debe servir a dos nichos: lectores que buscan contenido personalizado y emprendedores que quieren vender ebooks en plataformas comerciales (Amazon Kindle, Google Play Books, iBooks, Hotmart).

## Objetivo Principal
Crear un generador de ebooks con módulo editorial profesional que entregue productos listos para comercialización, con suscripciones configurables que generen 60% de utilidad basada en el costo de $3.5 USD por libro.

## COMPARACIÓN SIMPLIFICADA DE PLANES

### **PLAN FREEMIUM - "Prueba Gratis"** (Gratis)
**Propósito:** Probar la plataforma una vez

- ✅ **1 ebook único** (no renovable)
- ✅ **30 a 50 páginas máximo**
- ✅ **Formato PDF únicamente**
- ✅ **Géneros básicos** (5 opciones)
- ✅ **Español e Inglés**
- ❌ **Marca de agua "BUKO AI"**
- ❌ Sin edición de contenido
- ❌ Sin regeneraciones
- ❌ Solo plantilla básica
- ❌ Sin ISBN
- ✅ **Soporte por FAQ**

### **PLAN BÁSICO - "Uso Personal"** ($15.99/mes)
**Propósito:** Para lectores que quieren ebooks personalizados sin marca de agua

- ✅ **2 ebooks por mes**
- ✅ **30 a 150 páginas por ebook**  
- ✅ **Todos los formatos** (PDF, EPUB, DOCX)
- ✅ **Todos los géneros** disponibles
- ✅ **Español e Inglés**
- ✅ **SIN marca de agua**
- ✅ **5 regeneraciones** de capítulos por ebook
- ✅ **3 plantillas** de diseño
- ✅ **Edición básica** del contenido
- ❌ Sin ISBN
- ❌ Sin MOBI
- ✅ **Email support** (48h)

*Costo por ebook: $8.00 | Utilidad: 57%*

### **PLAN PROFESIONAL - "Uso Comercial"** ($29.99/mes) 
**Propósito:** Para emprendedores que quieren vender sus ebooks

- ✅ **5 ebooks por mes**
- ✅ **30 a 300 páginas por ebook**
- ✅ **Todos los formatos** (PDF, EPUB, DOCX, MOBI)
- ✅ **Todos los géneros + nichos especializados**
- ✅ **Multiidioma** (5 idiomas)
- ✅ **SIN marca de agua**
- ✅ **Regeneraciones ilimitadas**
- ✅ **10 plantillas premium**
- ✅ **Editor avanzado**
- ✅ **ISBN automático incluido**
- ✅ **SEO y metadatos optimizados**
- ✅ **Portadas personalizadas**
- ✅ **Analytics básicos**
- ✅ **Chat support prioritario**

*Costo por ebook: $6.00 | Utilidad: 71%*

---

## FLUJO OPERATIVO COMPLETO DEL USUARIO CLIENTE

### FASE 1: REGISTRO Y CONFIGURACIÓN INICIAL
**Paso 1.1 - Landing Page**
- Usuario llega a la página principal de BUKO AI
- Visualiza propuesta de valor, ejemplos de ebooks generados
- Comparación simple de 3 planes con calculadora de costo por ebook
- Testimonios por tipo de plan
- Hace clic en "Crear mi primer ebook gratis"

**Paso 1.2 - Registro de Usuario (HTMX)**
- Formulario de registro con validación en tiempo real:
  - Nombre completo 
  - Email (verificación instantánea de disponibilidad)
  - Ciudad y país (autocompletado)
  - Idioma nativo (español/inglés)
  - Teléfono con código de país
  - Contraseña (indicador de fortaleza)
- Acepta términos y condiciones
- Recibe email de verificación

**Paso 1.3 - Verificación y Dashboard**
- Usuario verifica email y accede al dashboard
- Se le asigna automáticamente plan Freemium
- Widget visible: "Plan Freemium - 1 ebook disponible (30-50 páginas)"

### FASE 2: CONFIGURACIÓN COMPLETA DEL EBOOK
**Paso 2.1 - Wizard de Configuración Completo (HTMX)**

**Pantalla 1 - Información Básica del Libro:**
- **Título del ebook** (contador de caracteres, máximo 100)
- **Subtítulo** (opcional, contador de caracteres, máximo 150)
- **Descripción/sinopsis** (área de texto expandible, 200-500 caracteres)
- **Género literario** (5 géneros en Freemium, 25+ géneros en planes pagos)
- **Subgénero/Categoría específica** (dependiente del género seleccionado)
- **Audiencia objetivo** (dropdown: Infantil, Juvenil, Adulto, Adulto Mayor)
- **Nivel de lectura** (Básico, Intermedio, Avanzado)

**Pantalla 2 - Especificaciones Técnicas:**
- **Número de páginas estimado (slider dinámico según plan):**
  - **Freemium:** 30-50 páginas
  - **Básico:** 30-150 páginas
  - **Profesional:** 30-300 páginas
- **Número de capítulos estimado** (calculado automáticamente: páginas/8 como base)
- **Idioma principal** (español/inglés Freemium, 5 idiomas en Profesional)
- **Tono de voz** (formal, casual, técnico, académico, conversacional, humorístico)
- **Perspectiva narrativa** (primera persona, tercera persona, omnisciente)
- **Tiempo verbal predominante** (pasado, presente, mixto)

**Pantalla 3 - Información del Autor y Publicación:**
- **Nombre del autor** (puede diferir del usuario registrado)
- **Pseudónimo** (opcional)
- **Biografía del autor** (opcional, 150-300 caracteres)
- **Foto del autor** (opcional, solo planes pagos)
- **Dedicatoria** (opcional, máximo 200 caracteres)
- **Agradecimientos** (opcional, máximo 500 caracteres)
- **ISBN personalizado** (opcional, solo Plan Profesional)
- **Serie/Colección** (opcional, si es parte de una serie)
- **Número de volumen** (si aplica)

**Pantalla 4 - Metadatos y Marketing:**
- **Keywords principales** (hasta 5 en Básico, hasta 10 en Profesional)
- **Categorías comerciales** (BISAC categories, solo Profesional)
- **Precio sugerido** (solo Profesional, con análisis de mercado)
- **Copyright/Licencia** (Creative Commons, All Rights Reserved, etc.)
- **Fecha de publicación deseada** (opcional)
- **Mercado objetivo** (país/región de venta principal)

**Pantalla 5 - Configuraciones Técnicas del Contenido:**
- **Estilo de capítulos** (numerados, con nombres, mixto)
- **Incluir tabla de contenidos** (automática)
- **Incluir índice** (solo para no ficción)
- **Incluir glosario** (opcional, para libros técnicos/educativos)
- **Incluir bibliografía** (automática para no ficción)
- **Elementos especiales** (checkboxes):
  - Diálogos frecuentes
  - Descripciones detalladas
  - Elementos técnicos/código
  - Listas y enumeraciones
  - Citas y referencias
  - Imágenes explicativas (placeholders)
  - Tablas de datos
  - Llamadas de atención (callouts)

**Paso 2.2 - Preview y Confirmación Completa**
- **Resumen completo** de toda la configuración
- **Estimación realista basada en configuración:**
  - Tiempo de generación estimado (basado en capítulos + complejidad)
  - Costo de procesamiento detallado
  - Formatos finales disponibles según plan
- **Vista previa de metadatos** como aparecerán en plataformas
- Botón "Generar Arquitectura del Libro"

### FASE 3: GENERACIÓN DE ARQUITECTURA CON MEMORIA CENTRAL

**Paso 3.1 - Procesamiento de Arquitectura Completa**
- Loading con mensaje: "Claude AI está diseñando la arquitectura completa de tu libro..."
- **Barra de progreso realista con streaming:**
  - Conecta con Claude AI API usando streaming
  - Progreso real basado en tokens generados vs tokens estimados
  - Estados: "Analizando configuración...", "Creando personajes...", "Estructurando capítulos...", "Generando conectores..."
- Notificación al completarse con resumen de elementos creados

**Paso 3.2 - Sistema de Arquitectura con Memoria Central Completa**
**Arquitectura Completa Generada:**

**Claude AI genera UNA SOLA VEZ:**
1. **Memoria Central del Libro Completa** (ejemplo conceptual, no limitante):
   ```json
   {
     "book_memory": {
       "metadata": {
         "title": "título completo",
         "subtitle": "subtítulo si aplica",
         "genre": "género principal",
         "subgenre": "subgénero",
         "tone": "tono seleccionado",
         "perspective": "perspectiva narrativa",
         "target_audience": "audiencia objetivo",
         "language": "idioma principal",
         "estimated_pages": 150,
         "total_chapters": 12
       },
       "main_characters": [
         {
           "name": "Ana García",
           "role": "protagonist",
           "age": 28,
           "key_traits": ["curious", "determined", "academic"],
           "background": "graduate student in archaeology",
           "character_arc": "from curious student to confident investigator",
           "speech_patterns": "formal but enthusiastic",
           "relationships": ["Dr. Smith - mentor", "Pedro - best friend"]
         }
       ],
       "secondary_characters": [
         {
           "name": "Dr. Smith",
           "role": "mentor/antagonist",
           "key_traits": ["mysterious", "knowledgeable", "secretive"],
           "importance": "holds key information"
         }
       ],
       "key_plot_elements": [
         {
           "element": "mysterious ancient symbol",
           "importance": "central mystery",
           "introduction_chapter": 1,
           "resolution_chapter": 10,
           "clues": ["appears in multiple books", "connects to lost civilization"]
         }
       ],
       "main_settings": [
         {
           "location": "Universidad Nacional Library",
           "description": "old stone building with rare books collection",
           "atmosphere": "mysterious and academic",
           "significance": "where mystery begins"
         }
       ],
       "narrative_structure": {
         "opening_hook": "discovery of mysterious symbol",
         "inciting_incident": "symbol appears in multiple sources",
         "plot_points": [
           {"chapter": 3, "event": "first major clue discovered"},
           {"chapter": 6, "event": "confrontation with Dr. Smith"},
           {"chapter": 9, "event": "revelation of truth"}
         ],
         "climax_chapter": 10,
         "resolution_style": "satisfying but leaves room for sequel"
       },
       "writing_guidelines": {
         "chapter_length_target": "12-15 pages each",
         "dialogue_frequency": "moderate",
         "description_detail": "rich but not excessive",
         "pacing": "steady with building tension",
         "recurring_themes": ["truth vs mystery", "academic discovery", "personal growth"]
       }
     }
   }
   ```

2. **Estructura Detallada de Capítulos** (ejemplo conceptual):
   ```json
   [
     {
       "chapter": 1,
       "title": "El Descubrimiento",
       "objective": "Ana encuentra el símbolo misterioso y se intriga",
       "characters_in_chapter": ["Ana"],
       "setting": "Universidad Nacional Library",
       "plot_elements_to_develop": ["mysterious ancient symbol"],
       "key_scenes": ["Ana studying late", "discovery of symbol", "initial research"],
       "chapter_arc": "curiosity to determination",
       "html_structure_requirements": [
         "h2 for chapter title",
         "p for narrative paragraphs",
         "blockquote for Ana's internal thoughts",
         "em for emphasized discoveries"
       ],
       "simple_connector": "Ana's discovery leads her to seek expert help, driving her to find Dr. Smith"
     }
   ]
   ```

**Paso 3.3 - Revisión de Arquitectura Completa (HTMX)**
- **Vista estructurada y completa:**
  - **Memoria Central** (expandible/colapsable, no editable)
  - **Estructura de capítulos** con objetivos detallados
  - **Mapa de personajes** con relaciones visuales
  - **Timeline de elementos de trama**
  - **Vista de conectores** entre capítulos
- **Opciones de edición limitada (según plan):**
  - **Freemium:** Solo visualización
  - **Básico:** Edición de títulos de capítulos y objetivos básicos
  - **Profesional:** Edición de conectores y elementos de trama (memoria central permanece fija)

### FASE 4: GENERACIÓN CON HTML ESTRUCTURADO Y CHUNKS POR CAPÍTULOS

**Paso 4.1 - Sistema de Generación con HTML Estandarizado**
El sistema debe generar contenido HTML estructurado usando clases CSS estandarizadas. Se proporciona como referencia el siguiente ejemplo conceptual de estructura (no limitante):

```python
# EJEMPLO CONCEPTUAL - NO OBLIGATORIO
class StructuredBookGenerator:
    def __init__(self, book_architecture):
        self.book_memory = book_architecture.book_memory
        self.story_so_far = ""
        self.html_standards = self.load_html_standards()
        
    def load_html_standards(self):
        # Ejemplo de estándares HTML - implementar según criterio técnico
        return {
            'chapter_title': '<h2 class="chapter-title" id="chapter-{num}">{title}</h2>',
            'paragraph': '<p class="narrative-paragraph">{content}</p>',
            'dialogue': '<p class="dialogue"><span class="speaker">{speaker}:</span> <span class="speech">"{speech}"</span></p>',
            # ... otros elementos según necesidades del proyecto
        }
```

**Paso 4.2 - Sistema de Chunks por Capítulos (No por Páginas)**
El sistema debe organizarse por capítulos completos, no por número de páginas, para mantener coherencia narrativa. Ejemplo conceptual (no obligatorio):

```python
# EJEMPLO CONCEPTUAL - IMPLEMENTAR SEGÚN CRITERIO TÉCNICO
def organize_chapters_into_chunks(chapters_list, max_chapters_per_chunk=3):
    """
    Organiza capítulos en chunks lógicos para procesamiento
    - Mantiene capítulos completos (no los divide)
    - Máximo 3 capítulos por chunk para mantener coherencia
    - Cada chunk procesa capítulos secuenciales
    """
    # Implementación específica según arquitectura elegida
```

**Paso 4.3 - Dashboard de Progreso Real con Streaming (HTMX)**
Implementar sistema de progreso en tiempo real conectado al streaming de Claude AI API. Ejemplo conceptual de funcionalidad (no limitante):

```javascript
// EJEMPLO CONCEPTUAL - IMPLEMENTAR SEGÚN DISEÑO TÉCNICO
class BookProgressTracker {
    constructor(bookId) {
        this.bookId = bookId;
        this.eventSource = null;
        this.startStreaming();
    }
    
    startStreaming() {
        // Conectar con API streaming de Claude AI
        // Mostrar progreso real basado en tokens generados
        // Actualizar estados en tiempo real
    }
}
```

**Dashboard con información real:**
- **Progreso por chunks:** "Procesando chunk 2 de 4"
- **Progreso por capítulo:** "Generando Capítulo 5 de 12: La Revelación"
- **Streaming en tiempo real:** "Tokens generados: 1,247 / ~2,800 estimados"
- **Memoria activa:** Muestra personajes activos y elementos de trama desarrollados
- **Vista previa:** Primeras líneas de cada capítulo completado

### FASE 5: REVISIÓN CON CONTENIDO HTML ESTRUCTURADO

**Paso 5.2 - Visualización con HTML Renderizado (HTMX)**
- **Viewer profesional** que renderiza el HTML estructurado
- **Vista de código** que muestra la estructura HTML para usuarios técnicos
- **Validador de estructura** que verifica la correcta aplicación de clases CSS
- **Navegación inteligente** usando los IDs de capítulos generados
- **Herramientas de edición** que mantienen la estructura HTML

**Paso 5.3 - Sistema de Edición que Preserva HTML**
- **Editor WYSIWYG** que mantiene las clases CSS estandarizadas
- **Regeneración de capítulos** que respeta la estructura HTML establecida
- **Validación automática** de estructura HTML tras cada edición

### FASE 6: **MÓDULO EDITORIAL CON HTML ESTRUCTURADO**

#### **6.1 PROCESAMIENTO DEL HTML ESTRUCTURADO**
**Sistema que Aprovecha la Estructura HTML:**

Ejemplo conceptual de procesamiento (implementar según arquitectura técnica elegida):

```python
# EJEMPLO CONCEPTUAL - NO OBLIGATORIO
class HTMLStructureProcessor:
    def __init__(self, book_html):
        self.soup = BeautifulSoup(book_html, 'html.parser')
        self.structure_map = self.analyze_html_structure()
    
    def analyze_html_structure(self):
        """Analiza la estructura HTML del libro completo"""
        return {
            'chapters': self.extract_chapters(),
            'headings': self.extract_heading_hierarchy(),
            'dialogues': self.extract_dialogues(),
            'descriptions': self.extract_descriptions(),
            'lists': self.extract_lists(),
            'tables': self.extract_tables(),
            'code_blocks': self.extract_code_blocks(),
            'quotes': self.extract_quotes(),
            'callouts': self.extract_callouts(),
            'images': self.extract_image_placeholders()
        }
```

#### **6.2 CONVERSIONES PROFESIONALES USANDO HTML ESTRUCTURADO**

El sistema debe convertir el HTML estructurado a todos los formatos finales aprovechando la estructura semántica:

**Para EPUB** usando EbookLib (ejemplo conceptual):
- Generar navegación automática desde estructura HTML
- Aplicar CSS específico según elementos detectados
- Crear TOC automáticamente desde títulos estructurados

**Para PDF** usando WeasyPrint (ejemplo conceptual):
- CSS específico basado en estructura detectada
- Optimizaciones por tipo de contenido (código, tablas, diálogos)
- Paginación inteligente respetando estructura

**Para MOBI** usando Calibre:
- Conversión optimizada desde EPUB estructurado
- Metadatos específicos para dispositivos Kindle

**Para DOCX** usando python-docx:
- Mapeo de clases HTML a estilos Word
- Estructura de documento con navegación

#### **6.3 ESTILOS CSS PROFESIONALES GENERADOS AUTOMÁTICAMENTE**

Ejemplo conceptual de CSS generado (implementar según estándares del proyecto):

```css
/* EJEMPLO CONCEPTUAL - ADAPTAR SEGÚN DISEÑO */
.chapter-title {
    font-family: 'Liberation Serif', serif;
    font-size: 1.8em;
    font-weight: bold;
    margin: 2em 0 1em 0;
    page-break-before: always;
    text-align: center;
    color: #2c3e50;
}

.narrative-paragraph {
    font-family: 'Liberation Serif', serif;
    font-size: 1em;
    line-height: 1.6;
    margin: 0 0 1em 0;
    text-align: justify;
    text-indent: 1.2em;
}

/* ... otros estilos según elementos detectados */
```

## ALMACENAMIENTO EN BASE DE DATOS CON HTML ESTRUCTURADO

### **Estructura de Base de Datos Actualizada** (ejemplo conceptual):
```python
# EJEMPLO CONCEPTUAL - ADAPTAR SEGÚN ARQUITECTURA TÉCNICA
class Book(db.Model):
    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, ForeignKey('users.id'))
    title = Column(String(200))
    book_memory = Column(JSON)  # Memoria central del libro
    html_standards = Column(JSON)  # Estándares HTML usados
    full_html_content = Column(Text)  # Contenido HTML completo del libro
    structure_analysis = Column(JSON)  # Análisis de estructura HTML
    creation_date = Column(DateTime, default=datetime.utcnow)
    last_modified = Column(DateTime, default=datetime.utcnow)

class Chapter(db.Model):
    id = Column(Integer, primary_key=True)
    book_id = Column(Integer, ForeignKey('books.id'))
    chapter_number = Column(Integer)
    title = Column(String(200))
    html_content = Column(Text)  # Contenido HTML estructurado del capítulo
    structure_elements = Column(JSON)  # Elementos detectados
    word_count = Column(Integer)
    generated_at = Column(DateTime, default=datetime.utcnow)
```

## PROMPTS ESPECIALIZADOS PARA HTML ESTRUCTURADO

### **Prompt de Referencia para Generación con HTML Estructurado** (guía conceptual, no obligatoria):
```
EJEMPLO DE PROMPT PARA GENERACIÓN DE CAPÍTULO CON HTML:
"Genera el capítulo [N]: [título] usando HTML estructurado con las clases CSS especificadas.

MEMORIA CENTRAL DEL LIBRO:
{book_memory}

HISTORIA HASTA AHORA:
{story_so_far}

OBJETIVO DE ESTE CAPÍTULO:
{chapter_objective}

ESTRUCTURA HTML REQUERIDA - USA EXACTAMENTE ESTAS CLASES:
- Título del capítulo: <h2 class="chapter-title" id="chapter-{N}">{title}</h2>
- Párrafos narrativos: <p class="narrative-paragraph">{content}</p>
- Diálogos: <p class="dialogue"><span class="speaker">{name}:</span> <span class="speech">"{dialogue}"</span></p>
[... otros elementos HTML según estándares definidos]

INSTRUCCIONES CRÍTICAS:
1. Usa EXCLUSIVAMENTE las clases CSS especificadas
2. Estructura el contenido con HTML semántico apropiado
3. Incluye todos los elementos narrativos necesarios
4. Mantén coherencia total con la MEMORIA CENTRAL del libro
5. El HTML debe ser válido y bien estructurado

RESPONDE SOLO CON EL HTML ESTRUCTURADO DEL CAPÍTULO."
```

## Stack Tecnológico Completo (100% OPEN SOURCE)

### Contenedorización y Orquestación
- **Docker**: Contenedorización completa
- **Docker Compose**: Orquestación de servicios

### Backend y Framework
- **Python 3.11+**: Lenguaje principal
- **Flask**: Framework web con blueprints modulares
- **Flask-SQLAlchemy**: ORM para base de datos
- **Flask-Migrate**: Migraciones
- **Flask-Login**: Autenticación
- **Flask-Mail**: Sistema de emails
- **Flask-WTF**: Formularios y CSRF
- **Flask-CORS**: Manejo de CORS

### Base de Datos y Cache
- **PostgreSQL 15+**: Base de datos principal
- **Redis**: Cache, sesiones y broker para Celery
- **SQLAlchemy**: ORM con relaciones simples y eficientes

### Procesamiento Asíncrono
- **Celery**: Cola de trabajos asíncronos
- **Celery Beat**: Tareas programadas
- **Flower**: Monitoreo de Celery

### Frontend y UX
- **HTMX**: Interacciones dinámicas sin JavaScript complejo
- **TailwindCSS**: Framework CSS para diseño responsivo
- **Alpine.js**: JavaScript mínimo para componentes complejos cuando HTMX no sea suficiente

### Análisis de Contenido Simplificado:
- **textstat**: Análisis de legibilidad y estadísticas de texto
- **python-language-tool**: Corrección gramatical
- **collections**: Análisis básico de frecuencia
- **re**: Expresiones regulares para patrones básicos
- **json**: Manejo simple de estructuras de datos
- **difflib**: Comparación de consistencia simple

### Procesamiento HTML Adicional:
- **BeautifulSoup4**: Parsing y manipulación de HTML estructurado
- **lxml**: Procesamiento rápido de XML/HTML
- **html5lib**: Parser HTML5 compliant para validación
- **bleach**: Sanitización de HTML para seguridad
- **cssselect**: Selectors CSS para manipulación de HTML

### Frameworks para Ebooks y Documentos (100% OPEN SOURCE)

#### Generación y Manipulación de DOCX:
- **python-docx**: Creación y modificación de documentos Word
- **docxtpl**: Templates avanzados con Jinja2
- **docx2txt**: Extracción de texto
- **docxcompose**: Combinación de documentos

#### Generación y Manipulación de PDF:
- **WeasyPrint**: Conversión HTML/CSS a PDF profesional
- **reportlab**: Generación programática de PDFs
- **PyPDF4**: Manipulación de PDFs (merge, split, rotate)
- **pdfplumber**: Extracción de texto y datos

#### Generación y Manipulación de EPUB:
- **EbookLib**: Creación completa de EPUB2/EPUB3
- **BeautifulSoup4**: Manipulación del HTML interno
- **epubcheck-python**: Validación automática
- **lxml**: Procesamiento XML/XHTML

#### Generación de MOBI:
- **Calibre**: Conversión completa via command line
- **subprocess**: Ejecución de comandos Calibre

#### Manipulación de HTML y Contenido:
- **BeautifulSoup4**: Parsing y manipulación de HTML/XML
- **lxml**: Procesamiento rápido de XML/HTML
- **bleach**: Sanitización de HTML
- **Markdown**: Conversión Markdown a HTML

#### Manipulación de Imágenes (OPEN SOURCE):
- **Pillow (PIL)**: Manipulación completa de imágenes
- **Wand**: Binding de ImageMagick para efectos avanzados
- **pdf2image**: Conversión de PDFs a imágenes
- **PyCairo**: Generación vectorial para elementos gráficos

#### Extracción y Procesamiento de Texto:
- **textract**: Extracción de texto de múltiples formatos
- **pdfplumber**: Extracción precisa de texto de PDFs
- **python-magic**: Detección de tipos de archivo
- **chardet**: Detección automática de codificación

### Integraciones Externas
- **Claude AI Sonnet 4**: Generación de contenido
- **PayPal SDK**: Pagos internacionales
- **MercadoPago SDK**: Pagos Latinoamérica
- **AWS SDK / Google Drive API / OneDrive API**: Almacenamiento

### Seguridad y Monitoreo
- **Gunicorn**: Servidor WSGI para producción
- **Nginx**: Reverse proxy
- **Structlog**: Logging estructurado
- **Werkzeug Security**: Hash de passwords

**Idiomas:** Inglés y Español (Profesional: +3 idiomas)
**Mercados:** Latinoamérica y Estados Unidos

## Arquitectura Docker

### Servicios Docker Compose
- **buko-web**: Aplicación Flask principal
- **buko-worker**: Workers Celery para procesamiento con memoria simple
- **buko-scheduler**: Celery Beat para tareas programadas
- **buko-redis**: Cache y broker de colas + cache de memoria del libro activa
- **buko-postgres**: Base de datos con volúmenes persistentes + almacenamiento de memoria central
- **buko-nginx**: Reverse proxy
- **buko-calibre**: Conversiones de formato

## MÓDULOS PRINCIPALES DE DESARROLLO

### 1. Sistema de Autenticación y Planes
- Registro con validación HTMX
- Sistema de roles y permisos por plan
- Middleware de validación de límites de páginas
- Dashboard de uso y límites

### 2. Configuración y Wizard de Ebooks
- Formulario multi-paso con HTMX
- **Slider dinámico de páginas** según plan activo
- Validaciones por plan en tiempo real
- Autoguardado en Redis
- Preview de configuración con estimaciones

### 3. **Motor de Arquitectura Simplificado**
- Integración con Claude AI Sonnet 4
- **Generación de memoria central** fija del libro (una sola vez)
- **Estructura simple de capítulos** con conectores básicos
- Streaming de respuestas
- Sistema de regeneraciones por plan
- **Cache simple** en Redis de arquitectura y memoria del libro

### 4. **Sistema de Generación Simplificado**
- Cola de Celery con priorización por plan
- **Generación secuencial simple** con memoria del libro + resumen acumulativo
- **División en chunks básica** que mantiene memoria y resumen
- Progress tracking en tiempo real
- Manejo de errores y reintentos
- **Validación simple** comparando con memoria central

### 5. Editor y Visualización
- Viewer de ebooks integrado
- **Vista de memoria del libro** siempre disponible
- Editor WYSIWYG (según plan)
- Sistema de versiones
- **Regeneración que respeta memoria central**

### 6. Módulo Editorial Profesional Completo
- **Pipeline de conversión** con herramientas 100% open source
- Aplicación automática de estilos por rango de páginas
- Generación de portadas con herramientas gratuitas
- Validación de archivos con bibliotecas open source

### 7. Sistema de Pagos y Suscripciones
- Integración PayPal y MercadoPago
- Facturación recurrente automatizada
- Manejo de upgrades/downgrades
- Dashboard de facturación

### 8. Catálogo y Gestión de Archivos
- Biblioteca personal de ebooks
- **Filtros por rango de páginas**
- Sistema de etiquetas
- Almacenamiento multi-proveedor
- Analytics de uso por extensión

### 9. **PANEL ADMINISTRATIVO COMPLETO CON HTMX**

#### **9.1 Dashboard Principal y Métricas de Negocio**
**Tecnologías específicas:**
- Flask-Admin personalizado con HTMX
- PostgreSQL con vistas optimizadas para métricas
- Redis para cache de dashboard
- Celery para generación de reportes pesados
- Chart.js para gráficos en tiempo real

**Funcionalidades del Dashboard Principal:**
- **Métricas en Tiempo Real (actualización cada 60 segundos con HTMX):**
  - Ingresos totales del día/semana/mes/año
  - Número de usuarios activos vs inactivos
  - Ebooks generados por plan (Freemium, Básico, Profesional)
  - Tasa de conversión de Freemium a planes pagos
  - Distribución de ebooks por rango de páginas (30-50, 50-150, 150-300)
  - Géneros más populares por plan
  - Idiomas más utilizados
  - Países con más usuarios activos

- **Gráficos Interactivos con HTMX:**
  - Línea de tiempo de ingresos con filtros por período
  - Gráfico de barras de conversión por plan
  - Pie chart de distribución de usuarios por país
  - Heatmap de actividad por horas del día
  - Comparativas mes a mes de KPIs principales

#### **9.2 Control de Ingresos, Ventas y Facturación**
**Módulo de Ingresos y Ventas (HTMX):**
- **Dashboard Financiero:**
  - **Ingresos Recurrentes Mensuales (MRR)** con proyección
  - **Ingresos Anuales Recurrentes (ARR)** 
  - **Churn Rate** por plan de suscripción
  - **Customer Lifetime Value (CLV)** por segmento
  - **Costo de Adquisición de Cliente (CAC)**
  - **Análisis de cohortes** de usuarios
  - **Forecasting** de ingresos básico

- **Reportes de Ventas (HTMX con filtros dinámicos):**
  - Ventas por período (diario, semanal, mensual, anual)
  - Ventas por plan de suscripción
  - Ventas por país y moneda
  - Análisis de abandono de carrito
  - Performance de promociones y descuentos
  - Comparativas con períodos anteriores

**Sistema de Facturación Completo:**
- **Gestión de Transacciones:**
  - Lista completa de transacciones con filtros avanzados
  - Estado de pagos (exitoso, pendiente, fallido, reembolsado)
  - Búsqueda por usuario, monto, fecha, método de pago
  - Detalles de cada transacción con metadata completa
  - Sistema de reembolsos automatizado

- **Facturación Automática:**
  - **Configuración de ciclos de facturación** por plan
  - **Manejo de pagos fallidos** con reintentos automáticos
  - **Notificaciones de vencimiento** configurables
  - **Suspensión automática** de cuentas morosas
  - **Reactivación automática** tras pago exitoso

#### **9.3 Sistema de Comunicaciones Administrable**
**Editor de Templates de Email (HTMX):**
- **Editor WYSIWYG integrado** con variables dinámicas
- **Templates configurables para:**
  - Bienvenida de nuevos usuarios
  - Confirmación de registro
  - Notificaciones de ebook completado
  - Recordatorios de pago
  - Alertas de vencimiento de suscripción
  - Newsletters promocionales
  - Emails de reactivación de usuarios inactivos
  - Notificaciones de soporte técnico

- **Sistema de Variables Dinámicas:**
  - {{nombre_usuario}}, {{plan_actual}}, {{ebooks_generados}}
  - {{fecha_vencimiento}}, {{ultimo_ebook}}, {{dias_inactivo}}
  - **Preview en tiempo real** con datos de usuario de prueba
  - **Testing de templates** con envío a email de prueba

- **Configuración de Comunicaciones:**
  - **Frecuencia de newsletters** (semanal, mensual, bajo demanda)
  - **Segmentación de audiencias** por plan, actividad, país
  - **Horarios optimizados** de envío por zona horaria
  - **Blacklist y whitelist** de emails

#### **9.4 Gestión de Usuarios y Soporte**
**Base de Datos de Usuarios (HTMX):**
- **Lista completa de usuarios** con búsqueda avanzada
- **Filtros múltiples:** Por plan, país, estado, fecha de registro
- **Perfil completo por usuario:**
  - Información personal y de contacto
  - Historial de suscripciones
  - Ebooks generados con estadísticas
  - Historial de transacciones
  - Notas internas del equipo

- **Acciones Administrativas:**
  - **Activar/desactivar usuarios** con razón documentada
  - **Upgrades/downgrades manuales** con justificación
  - **Reembolsos y créditos** con registro de motivo
  - **Reset de límites** para casos especiales

#### **9.5 Configuración del Sistema**
**Editor de Prompts de Claude AI:**
- **Editor con syntax highlighting** para prompts
- **Versionado de prompts** con rollback disponible
- **Testing de prompts** con resultados de prueba
- **Configuración por:**
  - Fase del proceso (arquitectura, generación, edición)
  - Género literario
  - Extensión del libro
  - Idioma de generación

**Configuración de Planes y Precios:**
- **Editor dinámico de características** por plan
- **Calculadora de precios** con márgenes automáticos
- **Simulador de impacto** de cambios de precio
- **Historial de cambios** de precios con fechas

**Gestión de Almacenamiento:**
- **Configuración multi-proveedor:**
  - AWS S3 con buckets configurables
  - Google Drive con autenticación OAuth
  - OneDrive con integración empresarial
  - Almacenamiento local para testing

### 10. Módulo de Salud y Monitoreo
- Monitoreo de todos los servicios Docker
- **Métricas de coherencia** usando memoria central del libro
- Sistema de logs estructurado
- Alertas automáticas por email
- Dashboard de salud con HTMX
- Descarga de logs filtrados

### 11. Sistema de Comunicaciones
- Email transaccional automatizado
- Notificaciones push para progreso
- Newsletter configurable
- Soporte integrado por plan

## REQUERIMIENTOS DE DOCUMENTACIÓN Y PRECISIÓN

### **Documentación Obligatoria para Todo el Desarrollo:**

1. **Documentación de Código:**
   - **Docstrings detallados** en todas las funciones y clases usando formato Google/NumPy
   - **Comentarios explicativos** en lógica compleja o algoritmos específicos
   - **Type hints** en Python para todas las funciones y métodos
   - **README completo** por cada módulo explicando propósito, instalación y uso

2. **Documentación de API:**
   - **Documentación completa de endpoints** usando Swagger/OpenAPI
   - **Ejemplos de request/response** para cada endpoint
   - **Códigos de error** documentados con explicaciones claras
   - **Rate limiting** y autenticación explicados

3. **Documentación de Base de Datos:**
   - **Diagrama ER** actualizado con todas las relaciones
   - **Documentación de cada tabla** con propósito y campos explicados
   - **Índices y constraints** documentados
   - **Scripts de migración** comentados y explicados

4. **Documentación de Configuración:**
   - **Variables de entorno** todas documentadas con valores ejemplo
   - **Configuración de Docker** explicada paso a paso
   - **Configuración de servicios externos** (Claude AI, PayPal, etc.)
   - **Guías de deployment** para diferentes entornos

5. **Documentación de Prompts:**
   - **Cada prompt** documentado con propósito y variables esperadas
   - **Ejemplos de input/output** para cada prompt
   - **Versionado de prompts** con changelog de cambios
   - **Mejores prácticas** para modificar prompts

### **Precisión Técnica Requerida:**

1. **Manejo de Errores:**
   - **Try/catch exhaustivo** en todas las operaciones críticas
   - **Logging detallado** de errores con contexto suficiente
   - **Fallbacks** para servicios externos (Claude AI, APIs de pago)
   - **Validación de datos** en todos los inputs de usuario

2. **Testing:**
   - **Unit tests** para todas las funciones críticas (mínimo 80% cobertura)
   - **Integration tests** para flujos completos de usuario
   - **API tests** para todos los endpoints
   - **Performance tests** para operaciones de generación de libros

3. **Seguridad:**
   - **Validación de inputs** exhaustiva
   - **Sanitización de HTML** generado por Claude AI
   - **Autenticación robusta** con rate limiting
   - **Auditoría de seguridad** documentada

4. **Performance:**
   - **Optimización de queries** de base de datos documentada
   - **Cache strategies** implementadas y documentadas
   - **Monitoring** de performance con métricas claras
   - **Escalabilidad** considerada en el diseño

5. **Monitoreo y Observabilidad:**
   - **Logging estructurado** en todo el sistema
   - **Métricas de negocio** implementadas y documentadas
   - **Health checks** para todos los servicios
   - **Alerting** configurado para incidentes críticos

## Instrucciones Específicas para Desarrollo

1. **Implementa configuración completa** en FASE 2 para minimizar inputs posteriores
2. **Sistema de progreso real** usando streaming de Claude AI API
3. **Generación con HTML estructurado** usando clases CSS estandarizadas
4. **Chunks organizados por capítulos** (no por páginas) manteniendo coherencia narrativa
5. **Almacenamiento en base de datos** del contenido HTML estructurado completo
6. **Módulo editorial** que aprovecha la estructura HTML para conversiones profesionales
7. **CSS automático** generado según elementos detectados en el HTML
8. **Validación de HTML** en tiempo real durante generación
9. **Sistema de edición** que preserva estructura HTML
10. **Conversiones optimizadas** usando la estructura HTML como base
11. **Performance optimizada** para procesamiento de HTML estructurado
12. **Testing completo** de estructura HTML y conversiones
13. **Panel administrativo completo** con control total del negocio
14. **Módulo editorial profesional** usando solo herramientas open source
15. **Sistema de comunicaciones** completamente configurable desde admin
16. **DOCUMENTACIÓN EXHAUSTIVA** de todo el código y funcionalidades
17. **PRECISIÓN TÉCNICA** en implementación y manejo de errores
18. **TESTING COMPREHENSIVO** con alta cobertura de código
19. **LOGGING Y MONITOREO** estructurado para observabilidad completa

**OBJETIVO FINAL: Sistema completo, bien documentado, técnicamente preciso y fácil de mantener que garantice coherencia narrativa sin complejidad excesiva. La memoria central del libro actúa como "biblia" del proyecto que garantiza consistencia, mientras el panel administrativo proporciona control total del negocio y el módulo editorial entrega productos completamente profesionales listos para comercialización, todo usando exclusivamente tecnologías open source sin costos adicionales, con documentación completa y precisión técnica en cada componente.**