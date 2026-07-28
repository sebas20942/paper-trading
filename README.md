# Agente de trading — proyecto de aprendizaje

Agente que opera acciones y ETFs de EE.UU. vía la API de Alpaca, con gestión
de riesgo, registro completo de decisiones y comparación obligatoria contra un
benchmark.

**Está diseñado para que descubras si tu estrategia sirve, no para que asumas
que sirve.**

---

## Expectativas realistas

Antes de instalar nada, para que no te agarre por sorpresa después:

- La estrategia incluida (cruce de medias móviles) **no tiene ventaja
  demostrada**. Es un ejemplo transparente para que el resto funcione.
- Con $50, un rendimiento excepcional del 20% anual son **$10**. El valor de
  este proyecto es lo que aprendes, no lo que ganas.
- Retirar dinero de Alpaca desde el exterior cuesta ~$50 en transferencia
  internacional. Considera estos $50 como matrícula, no como inversión.
- La mayoría de estrategias que se ven bien en backtest fallan en vivo. Eso
  no es mala suerte, es sobreajuste. Este proyecto está armado para que lo
  detectes.

---

## Instalación

### 1. Requisitos

Python 3.10 o superior.

```bash
git clone <tu-repo>   # o simplemente descomprime la carpeta
cd trading-agent
python3 -m venv venv
source venv/bin/activate          # en Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Crear cuenta en Alpaca

1. Ve a [alpaca.markets](https://alpaca.markets) y regístrate.
2. **Elige cuenta CASH, no MARGIN.** Con margin y menos de $25.000 te aplica
   la regla PDT (máximo 3 day trades cada 5 días) y te suspenden la cuenta si
   la violas. Con cash no existe ese problema.
3. Ve a la sección de **Paper Trading** y genera tus API keys ahí.
   Las llaves de paper y las de live son distintas — no las mezcles.

### 3. Configurar credenciales

Nunca las pongas dentro del código.

```bash
export ALPACA_API_KEY="tu_llave"
export ALPACA_SECRET_KEY="tu_secreto"
export ALPACA_PAPER="true"        # "false" solo cuando estés listo
```

En Windows PowerShell:
```powershell
$env:ALPACA_API_KEY="PKKASUDFYFNXBASWHJYWBHS2GM"
$env:ALPACA_SECRET_KEY="5ufLouMoLZXRqTynexAbr2UdpBjVwsu6ac3xre5rWJVD"
$env:ALPACA_PAPER="true"
```

Para que persistan, agrégalas a tu `~/.bashrc` o `~/.zshrc`.

---

## Uso

```bash
# Probar la estrategia sobre historia antes de operar
python backtest.py --anios 3 --capital 50

# Ejecutar un ciclo de decisión (una vez al día)
python agent.py

# Ver desempeño sin operar
python agent.py --reporte
```

### Automatizarlo

El agente está pensado para correr **una vez al día**, no en bucle. Con cron,
30 minutos después de la apertura del mercado (9:30 ET):

```cron
0 14 * * 1-5 cd /ruta/trading-agent && ./venv/bin/python agent.py >> cron.log 2>&1
```

(14:00 UTC ≈ 10:00 ET. Ajusta por horario de verano y por tu zona.)

---

## Archivos

| Archivo | Qué hace |
|---|---|
| `config.py` | Todos los parámetros y límites. Lo único que necesitas editar al principio. |
| `strategy.py` | La lógica de señales. **Este es el archivo que vas a reemplazar** cuando tengas una idea propia. |
| `risk.py` | Valida cada orden antes de enviarla. No lo desactives. |
| `agent.py` | Loop principal: lee datos, decide, ejecuta, registra. |
| `backtest.py` | Prueba la estrategia sobre datos históricos. |
| `decisiones.csv` | Se genera al correr. Registra **todas** las decisiones, incluidas las de no operar. Es tu material de análisis. |
| `estado.json` | Línea base, historial de equity, y el flag de detención. |
| `agente.log` | Log completo de ejecución. |

---

## Protecciones incluidas

Configurables en `config.py`:

- **Máximo $15 por posición** — con $50 de capital, nada puede concentrarse.
- **Máximo 3 posiciones abiertas** y **80% de exposición** (siempre deja caja).
- **Máximo 4 órdenes por día** — freno contra bugs que disparen en bucle.
- **Stop loss 8% / take profit 15%** por posición.
- **Kill switch al -25% del capital total**: cierra todo y se detiene
  permanentemente hasta que tú lo reactives a mano editando `estado.json`.

Las ventas nunca se bloquean por límites de riesgo — no queremos que un
contador de órdenes impida ejecutar un stop loss.

---

## Cómo saber si tu agente sirve

Cada vez que corres el agente, imprime esto:

```
DESEMPEÑO  (94 días corridos)
  Agente:                +3.10%   ($50.00 -> $51.55)
  SPY comprado y quieto: +7.40%
  Diferencia:            -4.30 puntos porcentuales
  -> El agente va ATRÁS del benchmark. Esto es lo normal.
```

**Esa comparación es todo el proyecto.** Si después de 6-12 meses tu agente no
le gana consistentemente a comprar SPY y no hacer nada, entonces no tienes una
estrategia — tienes una forma complicada de obtener un resultado peor. Y saber
eso con certeza, medido, ya vale más que los $50.

---

## Plan sugerido

| Fase | Duración | Qué hacer |
|---|---|---|
| 1 | Semana 1 | Instalar, correr en paper, leer `decisiones.csv` y entender cada decisión. |
| 2 | Semanas 2-4 | Correr backtests en varios períodos y tickers. Ver dónde falla la estrategia. |
| 3 | Meses 2-4 | Escribir tu propia `strategy.py`. Aquí está el aprendizaje real. |
| 4 | Meses 4-10 | Paper trading continuo. Medir contra benchmark. |
| 5 | Solo si fase 4 salió bien | Cambiar `ALPACA_PAPER=false` con los $50. |

No te saltes la fase 4. Es la única que produce evidencia.

---

## Advertencias técnicas

- El feed de datos gratuito de Alpaca es **IEX**, que tiene 15 minutos de
  delay y menos volumen que el consolidado (SIP, de pago). Para operar en
  horizonte de días es suficiente; para minutos, no.
- Las órdenes por monto en dólares (fraccionadas) **requieren mercado
  abierto** y `TimeInForce.DAY`. El agente verifica el reloj del mercado antes
  de enviar nada.
- En cuenta cash, el dinero de una venta tarda en liquidar (T+1). No esperes
  reinvertir el mismo día.
- **Impuestos:** si operas con dinero real desde Colombia, hay implicaciones
  tributarias (declaración de activos en el exterior, ganancias ocasionales).
  Consúltalo con un contador antes de la fase 5.

---

## Si algo falla

Revisa `agente.log` primero — registra todo, incluidos los errores completos.

Errores comunes:
- `Faltan credenciales` → las variables de entorno no están exportadas en esa terminal.
- `403 forbidden` → estás usando llaves de live con `PAPER=true`, o al revés.
- `Sin datos disponibles` → el ticker no tiene datos en el feed IEX, o el
  mercado nunca abrió en el rango pedido.
