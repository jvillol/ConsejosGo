# PokéRaid & Max Optimizer ⚔️🌀

Aplicación web interactiva para **Pokémon GO** que gestiona tu **Caja de Pokémon** personal y la de tus **Amigos Fijos** (`localStorage`), calculando matemáticamente el **Equipo Ideal**, tu **Contribución de Daño (DPS y TDO)** y el **Número Mínimo de Jugadores Adicionales** necesarios en Incursiones (Nivel 5, Mega, Primigenias, Oscuras, Élite) y Combates Max (**Dinamax** y **Gigamax**).

## ✨ Características Principales

- **Base de Datos Meta Actualizada (`data/pokemon_db.js`):**
  - Incluye a **Eternatus** (*Cañón Dinamax* y *Rayo Infinito*, más su forma jefe *Eternamax*), **Duraludon Gigamax** (*Gigaesquirla*), iniciales de Galar Gigamax (**Rillaboom**, **Cinderace**, **Inteleon**), iniciales de Kanto Gigamax (**Charizard**, **Blastoise**, **Venusaur**), **Gengar**, **Toxtricity**, **Machamp**, **Lapras**, **Kingler**, **Corviknight** y **Urshifu (Brusco/Fluido) Gigamax**.
  - Incluye a **Zacian (Espada Suprema)**, **Zamazenta (Escudo Supremo)**, **Mega Rayquaza**, **Groudon y Kyogre Primigenios**, **Necrozma Melena Crepuscular / Alas del Alba**, **Kyurem Negro / Blanco**, **Mewtwo Oscuro**, **Excadrill Dinamax**, **Blissey Dinamax** y los principales counters del meta.

- **Módulo 1: Mi Caja y Amigos Fijos con Caché Permanente (`js/box.js`):**
  - **Caché Permanente Doble (`localStorage` + `IndexedDB` + `navigator.storage.persist()`)**: Tus Pokémon, los equipos de tus amigos y tu configuración se guardan automáticamente y se sincronizan en segundo plano para que sigan ahí aunque cierres o vuelvas a abrir la web días después.
  - **Cálculo Automático de Nivel por PC**: Introduce directamente los **Puntos de Combate (PC)** y los IVs de tu Pokémon; la web calcula su nivel exacto (de 1.0 a 51.0 en pasos de 0.5) y estadísticas reales (`ATQ`, `DEF`, `PS`).
  - **Plantillas Rápidas 1-Tap**: Botones instantáneos para configurar en 1 toque (`⭐ 100% Nv. 50`, `⚔️ Raid Nv. 40`, `🌱 Atrapado Nv. 20`).
  - **Equipos de Amigos Fijos**: Registra a tus amigos habituales y guarda sus Pokémon reales para simular incursiones juntos.
  - **Backup JSON y Ordenación**: Ordena por PC, IV%, Nivel o Pokédex, y exporta/importa copias de seguridad en `.json`.

- **Módulo 2 y 3: Motor Matemático PvE, Diagnóstico de Daño/Aguante y Asesor de Caja (`js/engine.js` & `js/app.js`):**
  - **Explicación Matemática del Resultado (¿Por qué Ganas o Pierdes?)**:
    - **Por qué en Daño y Reloj**: Compara el **DPS Mínimo Exigido** por el jefe (`HP / Tiempo`) frente al **DPS Real de tu Grupo**, calcula el segundo exacto en que cae el jefe (o cuántos PS le quedan al agotarse el reloj) y desglosa qué porcentaje de tu daño proviene de Ataques Rápidos vs Cargados / Fases Max.
    - **Por qué en Aguante y Supervivencia**: Calcula cuántos PS quita el jefe por cada Ataque Rápido y Cargado a tu equipo, cuántos ataques cargados soporta cada Pokémon antes de debilitarse, cuántos segundos totales aguanta tu alineación en pie y cuántas bajas/re-entradas al lobby sufrirás (o si pierdes por caída de tus 3 Pokémon en Dinamax/Gigamax donde no hay re-lobby).
  - **Asesor Inteligente de Mejora de tu Caja (con Costes Reales)**:
    - Recomienda **qué Pokémon de tu caja subir de nivel** (a Nv. 40 sin XL o Nv. 50) mostrando cuántos PC, `+DPS/s`, `+TDO`, `+% de vida del jefe` y el **coste exacto de Polvo Estelar, Caramelos y Caramelos XL** (incluyendo sobrecoste Oscuro `x1.2`), con botón de 1 clic para actualizarlos.
    - Recomienda **cambios de Ataque Rápido o Cargado con MT** avisando cuándo un movimiento requiere **MT Élite (Legado/Evento ✨)** frente a **MT Normal**, y **mejoras de Nivel de Ataque Max** con su coste en **Partículas Max**.
  - **Utilidades Directas en Sala y Captura (v3.0)**:
    - **🎯 Tabla de PC de Captura 100% IV (Hundo)**: Muestra el rango `10/10/10 – 15/15/15` a **Nivel 20** y **Nivel 25 con Clima** (resolviendo automáticamente la forma base al derrotar Megas/Primigenios y fijando Nivel 20 en Nodos Dinamax/Gigamax).
    - **🔎 Generador de Cadenas de Búsqueda para Pokémon GO**: Copia en 1 clic la cadena de números Pokédex de tu equipo ideal o un filtro de ataques eficaces (`@1,@2,@3`) para pegarlo directamente en la sala del juego.
    - **🌟 Ranking Global de Mejores Counters del Juego**: Compara los mejores atacantes Raid/Mega o los mejores Rematadores + Tanques Max (`0.5s`) existentes hoy en Pokémon GO contra el jefe actual, indicando cuáles tienes ya en caja y permitiendo añadirlos en 1 clic.
    - **📄 Duplicado en 1 Clic y PWA Offline (`manifest.json` + `sw.js`)**: Clona Pokémon repetidos al instante e instala la web en la pantalla de inicio del móvil para usarla incluso sin cobertura durante incursiones presenciales.
  - **4 Modalidades PvE con Reglas y Capacidades Oficiales**:
    - **⚔️ Raids (Nv. 1, 3, 5, Oscuras, Élite)**: **6 Pokémon/jugador** (máx. 1 Mega/Primigenio por equipo, permite re-lobby) · **Sala máx. 20 jugadores**.
    - **🧬 Mega Raids (Mega y Mega Legendaria / Primigenia)**: **6 Pokémon/jugador** (máx. 1 Mega/Primigenio por equipo, permite re-lobby) · **Sala máx. 20 jugadores**.
    - **⚡ Combates Dinamax (Nv. 1 a Nv. 5)**: **3 Pokémon Max/jugador** (sin Megas, sin re-lobby, sin Party Power) · **Sala máx. 4 jugadores** (1 patrulla).
    - **🌀 Combates Gigamax (Nv. 6)**: **3 Pokémon Max/jugador** (sin Megas, sin re-lobby, sin Party Power) · **Sala máx. 40 jugadores** (hasta 10 patrullas de 4).
  - Fórmula oficial de daño de Pokémon GO con `CPM`, `STAB (1.2x)`, debilidades elementales (`1.6x` y `2.56x`), Amistad, Clima, Mega activa y **Juego en Equipo (Party Power de 2, 3 o 4 jugadores)**.
  - **Compañeros Random por Nivel**: Añade jugadores desconocidos que entren a la sala categorizándolos en **Nivel Alto (Nv. 40-50)**, **Nivel Medio (Nv. 30-39)** o **Nivel Bajo (Nv. 20-29)** para sumar su daño estimado al grupo.
  - **Simulación Co-op Real**: Combina tu equipo + equipos de amigos fijos + compañeros random en tiempo real.
  - **Desglose Ultra-Claro de Compañeros Necesarios**:
    - *🔥 Hardcore*: Compañeros con meta Nv. 40-50 y Party Power (~35% daño c/u).
    - *⚡ Estándar*: Compañeros de nivel medio Nv. 30-35 (~20% daño c/u).
    - *🛡️ Casual*: Compañeros con recomendados del juego (~10% daño c/u).
  - Distinción automática entre **Incursiones (Top 6 Atacantes)** y **Combates Max (Patrulla de 3: 2 Tanques/Cargadores de 0.5s + 1 Rematador Max)**.

## 📱 Optimización Móvil

- Barra de navegación inferior fija para uso cómodo con una sola mano.
- Prevención de zoom automático en iOS/Android y controles táctiles de 44px de altura mínima.

## 🚀 Uso

Abre directamente el archivo `index.html` en cualquier navegador moderno o actívalo como GitHub Pages desde la pestaña *Settings > Pages* de tu repositorio.
