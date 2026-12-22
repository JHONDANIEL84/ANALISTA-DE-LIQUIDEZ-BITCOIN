# Radar de Liquidez BTC

Aplicación web autónoma (sin backend propio) que analiza en **tiempo real** la liquidez de Bitcoin combinando profundidad del **Order Book** y clusters estimados de **liquidaciones**, indicando hacia qué zona es más probable que se acerque el precio con alertas visuales y sonoras.

## Características

- **Conexión en vivo multi-exchange** (con cascada y respaldo automático):
  1. **OKX Futures (`BTC-USDT-SWAP`)** — WebSocket (`trades`, `books5`, `funding-rate`, `liquidation-orders`) + snapshot REST profundo (`books-full?sz=5000`, velas `15m`, *Open Interest*, liquidaciones recientes).
  2. **Binance Futures (`BTCUSDT`)** — WebSocket (`depth20`, `aggTrade`, `markPrice`, `forceOrder`) + REST (`depth`, `klines`, `openInterest`, `premiumIndex`).
  3. **Coinbase Spot (`BTC-USD`)** — WebSocket (`matches`) + REST (`book?level=2`, `candles`, `stats`).
  4. **Simulación local** — solo como respaldo si todos los exchanges están bloqueados o sin conexión, o si se selecciona manualmente para probar alertas.
- **Modelo cuantitativo de atracción ("Imanes de Liquidez")**:
  - Agrupación configurable en buckets (`$25`, `$50`, `$100`, `$250`) y rango (`±1%`, `±2%`, `±3.5%`).
  - Estimación de clusters de liquidación (100x / 50x / 25x) usando máximos/mínimos de velas `15m`, volumen, *Open Interest* y *Funding Rate*, sumados a liquidaciones reales en vivo.
  - Bonus de confluencia cuando coinciden un muro del libro y un cluster de liquidación.
  - Ponderación ajustable en vivo (*Order Book*, *Liquidaciones*, *CVD 60s*, *Funding Rate* y decaimiento por distancia `α`).
- **Mapa visual interactivo (`<canvas>`)**:
  - Velas `15m`, trayectoria reciente en vivo, bandas de calor, perfil apilado de profundidad + liquidaciones, flecha direccional, marcadores **IMÁN #1 / #2** y tooltip interactivo.
- **Alertas visuales y sonoras**:
  - Sonidos sintetizados con Web Audio API (sin archivos de audio externos).
  - Umbral (`55%–85%`) y cooldown (`20s–5min`) configurables.
  - Historial con seguimiento automático de precisión (**En curso**, **Alcanzado ✓**, **Invalidado**).
- **Tema oscuro / claro** integrado y diseño adaptable a escritorio y móvil.

## Cómo usar

### Opción 1: Abrir localmente
Abre `index.html` directamente en tu navegador (Chrome, Firefox, Edge o Safari). No requiere Node.js ni Python ni servidor propio.

### Opción 2: Servidor local rápido
```bash
python3 -m http.server 8080
```
Luego abre `http://localhost:8080`.

### Opción 3: GitHub Pages
En la configuración del repositorio (**Settings → Pages**), selecciona la rama `main` y la carpeta `/ (root)` para publicar la aplicación en una URL web. *(Nota: en repositorios privados, GitHub Pages requiere GitHub Pro/Team o cambiar el repositorio a público).*

## Aviso

Los clusters de liquidación son estimaciones estadísticas calculadas con datos públicos del mercado. Esta herramienta es únicamente informativa y educativa; **no constituye asesoría financiera**.
