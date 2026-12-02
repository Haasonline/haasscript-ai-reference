# Technical Analysis

181 functions across 3 categories.

## Categories

- [Easy Indicators](#easy-indicators) (62 commands)
- [Technical Analysis](#technical-analysis) (110 commands)
- [Technical Analysis Helpers](#technical-analysis-helpers) (9 commands)

---

# Easy Indicators

## EasyABANDS

```lua
EasyABANDS(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the ABANDS, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template. Signals are generated when price breaks above Upper and below Lower band.

---

## EasyADOSC

```lua
EasyADOSC(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the ADOSC, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on ADOSC, it's MA and selected signal type.

---

## EasyAlice

```lua
EasyAlice([interval])
```

Automatically defines the input fields, calculates the Alice signal based on the Haasonline Intelli Alice bot. By default Alice works on a 2 minute interval., plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the Intelli-Bot Alice.

---

## EasyAO

```lua
EasyAO(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the AO, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on AO, it's MA and selected signal type.

---

## EasyAPO

```lua
EasyAPO(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the APO, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on APO, it's MA and selected signal type.

---

## EasyAROON

```lua
EasyAROON(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the AROON, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetThresholdSignal() template.

---

## EasyAROONOSC

```lua
EasyAROONOSC(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the AROONOSC, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetThresholdSignal() template.

---

## EasyBBANDS

```lua
EasyBBANDS(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the BBANDS, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template. Signals are generated when price breaks above Upper and below Lower band.

---

## EasyBBANDSB

```lua
EasyBBANDSB(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the BBANDS %B, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template on Bollinger %B, (close - lower) / (upper - lower): 0 at the lower band, 1 at the upper. With the default levels it goes long when price closes below the lower band and short when it closes above the upper band.

---

## EasyBBANDSW

```lua
EasyBBANDSW(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the BBANDS %W, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template. Signals are generated when price breaks above Upper and below Lower band.

---

## EasyBOP

```lua
EasyBOP(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the BOP, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on BOP, it's MA and selected signal type.

---

## EasyCCI

```lua
EasyCCI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the CCI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on CCI, it's MA and selected signal type.

---

## EasyCDL

```lua
EasyCDL(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the CDL, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on selected Candle Pattern.

---

## EasyCMF

```lua
EasyCMF(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the CMF, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on CMF, its MA and the selected signal type. The default signal is long above 0 and short below 0.

---

## EasyCMO

```lua
EasyCMO(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the CMO, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on CMO, it's MA and selected signal type.

---

## EasyCOPPOCK

```lua
EasyCOPPOCK(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the COPPOCK, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on COPPOCK, it's MA and selected signal type.

---

## EasyCRSI

```lua
EasyCRSI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the CRSI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template.

---

## EasyDMI

```lua
EasyDMI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the ADX, +DI, -DI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on ADX level and +DI/-DI crossover.

---

## EasyDONCHIAN

```lua
EasyDONCHIAN(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the DONCHIAN, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template. Signals are produced when price breaks above upper or below lower band.

---

## EasyDPO

```lua
EasyDPO(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the DPO, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on DPO, it's MA and selected signal type.

---

## EasyDX

```lua
EasyDX(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the DX, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetThresholdSignal() template.

---

## EasyDynamicLongShortLevels

```lua
EasyDynamicLongShortLevels(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the DynamicBuySellLevel, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on dynamic short/long level.

---

## EasyFastRSI

```lua
EasyFastRSI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the FastRSI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on FastRSI & RSI values and selected signal type.

---

## EasyFIBONACCI

```lua
EasyFIBONACCI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the FIBONACCI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on FIBONACCI.

---

## EasyFixedLongShortLevels

```lua
EasyFixedLongShortLevels(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the FixedLongShort, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on fixed long/short levels.

---

## EasyFVG

```lua
EasyFVG(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the Fair Value Gaps (FVG), plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a long signal while price (the newest closed close) is inside an open bullish gap, a short signal while it is inside an open bearish gap, and no signal otherwise. Draws one box per open gap, from candle C (the newest of the three) on to the latest candle; with the Show Mitigated input on, mitigated gaps stay as dimmed boxes that end on the candle that mitigated them.

---

## EasyHMA

```lua
EasyHMA(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the HMA, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetAboveBelowSignal() template. The signal is long while the faster HMA is above the slower HMA and short while it is below, on every update, not only at the moment they cross.

---

## EasyICHIMOKU

```lua
EasyICHIMOKU(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the ICHIMOKU, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on ICHIMOKU and selected signal type.

---

## EasyIMI

```lua
EasyIMI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the IMI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on IMI, it's MA and selected signal type.

---

## EasyKELTNER

```lua
EasyKELTNER(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the KELTNER, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template. Signals are produced when price breaks above upper or below lower band.

---

## EasyKRI

```lua
EasyKRI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the KRI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on KRI, it's MA and selected signal type.

---

## EasyKST

```lua
EasyKST(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the KST, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on KST and selected signal type.

---

## EasyLINEARREG

```lua
EasyLINEARREG(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the LINEARREG, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetAboveBelowSignal() template.

---

## EasyMA

```lua
EasyMA(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the MA, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetAboveBelowSignal() template. The signal is long while the faster MA is above the slower MA and short while it is below, on every update, not only at the moment they cross.

---

## EasyMACD

```lua
EasyMACD(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the MACD, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on MACD and selected signal type.

---

## EasyMFI

```lua
EasyMFI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the MFI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on MFI, it's MA and selected signal type.

---

## EasyMOM

```lua
EasyMOM(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the MOM, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on MOM, it's MA and selected signal type.

---

## EasyOBV

```lua
EasyOBV(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the OBV, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on OBV, it's MA and selected signal type.

---

## EasyPPO

```lua
EasyPPO(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the PPO, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on PPO and selected signal type.

---

## EasyRMA

```lua
EasyRMA(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the RMA, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetAboveBelowSignal() template. The signal is long while the faster RMA is above the slower RMA and short while it is below, on every update, not only at the moment they cross.

---

## EasyROC

```lua
EasyROC(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the ROC, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on ROC, it's MA and selected signal type.

---

## EasyRSI

```lua
EasyRSI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the RSI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template.

---

## EasyRVWAP

```lua
EasyRVWAP(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the RVWAP, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

With a band multiplier of 0, returns a long signal while price is above the rolling VWAP and a short signal while it is below. With bands, returns a signal based on the GetBuySellLevelSignal() template: long below the lower band, short above the upper band.

---

## EasySAR

```lua
EasySAR(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the SAR, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on SAR.

---

## EasySlowRSI

```lua
EasySlowRSI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the SlowRSI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on SlowRSI & RSI values and selected signal type.

---

## EasySQZMOM

```lua
EasySQZMOM(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the SQZMOM, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns no signal while the squeeze is on (volatility compressed). Otherwise a long signal while momentum is above zero and a short signal while it is below.

---

## EasySSTOCH

```lua
EasySSTOCH(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the SSTOCH, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template.

---

## EasySTC

```lua
EasySTC(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the STC, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template.

---

## EasySTOCH

```lua
EasySTOCH(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the STOCH, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on %K, %D and selected signal type.

---

## EasySTOCHF

```lua
EasySTOCHF(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the STOCHF, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetCrossOverUnderSignal() template.

---

## EasySTOCHRSI

```lua
EasySTOCHRSI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the STOCHRSI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetCrossOverUnderSignal() template.

---

## EasySUPERSMOOTHER

```lua
EasySUPERSMOOTHER(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the SUPERSMOOTHER, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetAboveBelowSignal() template. The signal is long while the faster SUPERSMOOTHER is above the slower SUPERSMOOTHER and short while it is below, on every update, not only at the moment they cross.

---

## EasySUPERTREND

```lua
EasySUPERTREND(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the SUPERTREND, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a long signal while price is above the SuperTrend line (uptrend) and a short signal while it is below (downtrend).

---

## EasyTRIX

```lua
EasyTRIX(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the TRIX, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on TRIX, it's MA and selected signal type.

---

## EasyTSI

```lua
EasyTSI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the TSI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on TSI, it's MA and selected signal type.

---

## EasyUDRSI

```lua
EasyUDRSI(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the UDRSI, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template.

---

## EasyULTOSC

```lua
EasyULTOSC(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the ULTOSC, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on ULTOSC, it's MA and selected signal type.

---

## EasyVWAP

```lua
EasyVWAP(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the VWAP, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

With a band multiplier of 0, returns a long signal while price is above the daily VWAP and a short signal while it is below. With bands, returns a signal based on the GetBuySellLevelSignal() template: long below the lower band, short above the upper band.

---

## EasyVWMA

```lua
EasyVWMA(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the VWMA, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a long signal while price is above the VWMA and a short signal while it is below.

---

## EasyWAVETREND

```lua
EasyWAVETREND(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the WAVETREND, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a long signal when WT1 crosses above WT2 while WT1 is below the oversold level, a short signal when WT1 crosses below WT2 while WT1 is above the overbought level, and no signal otherwise. WT2 is the 4-period SMA of WT1.

---

## EasyWILLR

```lua
EasyWILLR(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the WILLR, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetBuySellLevelSignal() template.

---

## EasyZLMA

```lua
EasyZLMA(chartIndex, [name], [interval])
```

Automatically defines the input fields, calculates the ZLMA, plots the chart and returns the signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `chartIndex` | `number` | Yes | Chart index on which to plot. |
| `name` | `string` | No | Unique name of the indicator. |
| `interval` | `number` | No | Used interval for price data. Default is 0 and the main interval will be used. |

**Returns:** `enum`

Returns a signal based on the GetAboveBelowSignal() template. The signal is long while the faster ZLMA is above the slower ZLMA and short while it is below, on every update, not only at the moment they cross.

---


# Technical Analysis

## ABANDS

```lua
ABANDS(high, low, close, period)
```

Acceleration Bands (ABANDS) created by Price Headley.
                            Plots bands around a simple moving average as the midpoint and the upper and lower
                            bands are of equal distance from this midpoint.
                            Look for breakouts outside these bands, while also using the shorter time frames
                            to define likely support and resistance levels at the lower and upper Acceleration Bands. This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `dynamic`

Returns an array with 3 results arrays. Upper on index 1, middle on index 2 and lower on index 3.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `upper` | `HaasNumberCollection` | Upper bands of the ABands. |
| 2 | `middle` | `HaasNumberCollection` | Middle bands of the ABands. |
| 3 | `lower` | `HaasNumberCollection` | Lower bands of the ABands. |

---

## AD

```lua
AD(high, low, close, volume)
```

Accumulation/Distribution Line (AD) Developed by Marc Chaikin, the Accumulation Distribution
Line is a volume-based indicator designed to measure the cumulative flow of money into and out of a security. Chaikin
originally referred to the indicator as the Cumulative Money Flow Line. As with cumulative indicators, the Accumulation
Distribution Line is a running total of each period's Money Flow Volume. First, a multiplier is calculated based on the
relationship of the close to the high-low range. Second, the Money Flow Multiplier is multiplied by the period's volume
to come up with a Money Flow Volume. A running total of the Money Flow Volume forms the Accumulation Distribution Line. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `volume` | `HaasNumberCollection` | Yes | Market volume array. |

**Returns:** `HaasNumberCollection`

Returns the AD result.

---

## ADOSC

```lua
ADOSC(high, low, close, volume, fastPeriod, slowPeriod)
```

Developed by Marc Chaikin, the Chaikin Oscillator (ADOSC) measures the momentum of the
Accumulation Distribution Line using the MACD formula. (This makes it an indicator of an indicator.)
The Chaikin Oscillator is the difference between the 3-day and 10-day EMAs of the Accumulation Distribution
Line. Like other momentum indicators, this indicator is designed to anticipate directional changes in the
Accumulation Distribution Line by measuring the momentum behind the movements.
A momentum change is the first step to a trend change. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `volume` | `HaasNumberCollection` | Yes | Market volume array. |
| `fastPeriod` | `number` | Yes | Fast period length. |
| `slowPeriod` | `number` | Yes | Slow period length. |

**Returns:** `HaasNumberCollection`

Returns the ADOSC result.

---

## ADX

```lua
ADX(high, low, close, period)
```

The Average Directional Index (ADX) depicts a presence or absence of a trend.
ADX advices on the strength of the dominant forces that move market prices here and now.
In other words, ADX advices on trend tendencies: whether the trend is going to continue
and strengthen or it is about to lose its positions. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ADX result.

---

## ADXR

```lua
ADXR(high, low, close, period)
```

Average Directional Movement Index Rating (ADXR) is a smoothed version
of ADX indicator and is used as a rating of the Directional Movement while smoothing out ADX values.
If to compare ADXR to ADX, the smoother ADXR doesn't depend much on fast short-term market turns and
reversals, which allows to minimize trading risks when relying on ADXR in the long term. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ADXR result.

---

## AO

```lua
AO(hl2prices, shortLength, longLength)
```

The Awesome Oscillator (AO) shows the difference in between the 5 SMA and 34 SMA.
If to be precise, 5 SMA of mid-prices is subtracted from 34 SMA of mid-prices which allows to see the market momentum. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `hl2prices` | `HaasNumberCollection` | Yes | Middle prices array ([High + Low] / 2). |
| `shortLength` | `number` | Yes | Shorter period length. |
| `longLength` | `number` | Yes | Longer period length. |

**Returns:** `HaasNumberCollection`

Returns the AO result.

---

## APO

```lua
APO(prices, fastPeriod, slowPeriod, [maType])
```

The Absolute Price Oscillator (APO) displays the difference between two
exponential moving averages of an asset's price and is expressed as an absolute value. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `fastPeriod` | `number` | Yes | Faster period length. |
| `slowPeriod` | `number` | Yes | Slower period length. |
| `maType` | `enum` | No | MA type used in the calculation. |

**Returns:** `HaasNumberCollection`

Returns the APO result.

---

## AROON

```lua
AROON(high, low, period)
```

Aroon indicator is a young one, developed by Tushar Chande in 1995.
Aroon was created to measure the strength of a trend and potentials for its continuation as well
as the quality and type of the trend: up-trend, down-trend or sideways moving market. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `dynamic`

Returns an array with 2 results arrays. Aroon down on index 1 & Aroon up on index 2.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `aroonDn` | `HaasNumberCollection` | Aroon Down. |
| 2 | `aroonUp` | `HaasNumberCollection` | Aroon Up. |

---

## AROONOSC

```lua
AROONOSC(high, low, period)
```

Aroon oscillator is based on Aroon Indicator. Aroon Oscillator is
a trend-following indicator that illustrates the strength of a current trend and its potentials to last. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the AROONOSC result.

---

## ATR

```lua
ATR(high, low, close, period)
```

The Average True Range (ATR), developed by Wilder, gives traders a feel of what the historical volatility
was in order to prepare for trading in the actual market.
Currency pairs that get lower ATR readings suggest lower market volatility, while currency pairs with higher
ATR indicator readings require appropriate trading adjustments according to higher volatility. 
Wilder used the Moving average to smooth out the ATR indicator readings, so that ATR looks the way we know it. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ATR result.

---

## AVGDEV

```lua
AVGDEV(close, period)
```

The Average Deviation (AVGDEV) is simply an averaged version of the Standard Deviation (STDDEV). This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the AVGDEV result.

---

## AVGPRICE

```lua
AVGPRICE(open, high, low, close)
```

The Average Price (AVGPRICE) is the price between open, high, low and close (aka OHLC/4). This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `open` | `HaasNumberCollection` | Yes | Open prices array. |
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |

**Returns:** `HaasNumberCollection`

Returns the AVGPRICE result.

---

## BBANDS

```lua
BBANDS(prices, period, devUp, devDn, [maType])
```

The Bollinger Band (BBANDS) study created
                            by John Bollinger plots upper and lower envelope bands around the
                            price of the instrument. The width of the bands is based on the
                            standard deviation of the closing prices from a moving average of
                            price. This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `devUp` | `number` | Yes | Standard deviation above the middle bands. |
| `devDn` | `number` | Yes | Standard deviation below the middle bands. |
| `maType` | `enum` | No | MA type used in the calculation. |

**Returns:** `dynamic`

Returns an array with 3 results arrays. Upper on index 1, middle on index 2 and lower on index 3.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `upper` | `HaasNumberCollection` | Upper band of the BBands. |
| 2 | `middle` | `HaasNumberCollection` | Middle band of the BBands. |
| 3 | `lower` | `HaasNumberCollection` | Lower band of the BBands. |

---

## BETA

```lua
BETA(prices1, prices2, period)
```

The Beta (BETA) value measures how strongly a coin moves with a benchmark market, from the returns of both over the lookback period.
A value above 1 means the coin is more volatile than the benchmark, a value below 1 means it is less volatile.
Pass the benchmark first and the coin second: BETA(market, asset, period) returns the beta of the second input measured against the first.
For example, with BTC as the benchmark, BETA(btcPrices, ethPrices, 20) gives ETH's beta against BTC.
Swapping the two inputs returns the benchmark's beta against the coin instead, which is a different number, not the same value inverted.
This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices1` | `HaasNumberCollection` | Yes | The benchmark market's source data, for example BTC. The result is measured against this input. |
| `prices2` | `HaasNumberCollection` | Yes | The asset's source data. The result is this input's beta against the benchmark. |
| `period` | `number` | Yes | Lookback period length. |

**Returns:** `HaasNumberCollection`

Returns the BETA result.

---

## BOP

```lua
BOP(open, high, low, close)
```

The Balance of Power (BOP) indicator measures the market
strength of buyers against sellers by assessing the ability of each side to drive prices to an extreme level.
The resulting values can be smoothed by a moving average. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `open` | `HaasNumberCollection` | Yes | Open prices array. |
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |

**Returns:** `HaasNumberCollection`

Returns the BOP result.

---

## CCI

```lua
CCI(high, low, close, period)
```

The Commodity Channel Index (CCI) compares the current price to an
average price over a period of time. The indicator fluctuates above or below zero,
moving into positive or negative territory. CCI is relatively high when prices are
far above their average, but is relatively low when prices are far below their average.
In this manner, CCI can be used to identify overbought and oversold levels, or to confirm trends. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the CCI result.

---

## CDL

```lua
CDL(open, high, low, close, type, [penetration])
```

Candlestick pattern finder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `open` | `HaasNumberCollection` | Yes | Open prices array. |
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `type` | `enum` | Yes | The Candle Pattern (CDL) type. |
| `penetration` | `number` | No | Penetration threshold. |

**Returns:** `HaasNumberCollection`

Returns a value. 0 is not found. Above 0 is long pattern found. Below 0 is short pattern found.

---

## ChandelierExitLong

```lua
ChandelierExitLong(high, close, low, [depth], [multiplier])
```

Calculates the chandelier exit long price.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `depth` | `number` | No | Depth length. Default is 20. |
| `multiplier` | `number` | No | ATR multiplier. Default is 3. |

**Returns:** `number`

Returns the target price.

---

## ChandelierExitShort

```lua
ChandelierExitShort(high, close, low, [depth], [multiplier])
```

Calculates the chandelier exit short price.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `depth` | `number` | No | Depth length. Default is 20. |
| `multiplier` | `number` | No | ATR multiplier. Default is 3. |

**Returns:** `number`

Returns the target price.

---

## CHOP

```lua
CHOP(high, low, close, period)
```

The Choppiness Index, designed by E.W. Dreiss, is an indicator which is directionless. This means it doesn't show the market direction,
                            rather reflects whether the market is choppy (trades sideways) or smooth (trending). The general way of interpreting
                            this index is that higher values mean the market is choppy, while lower values equal directional movement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the CHOP result.

---

## CMF

```lua
CMF(high, low, close, volume, period)
```

The Chaikin Money Flow (CMF), developed by Marc Chaikin, measures buying and selling pressure over a period.
Each candle's volume counts as buying when it closes near its high and as selling when it closes near its low
(the money flow multiplier, from -1 to 1). CMF is the sum of that money flow volume over the period divided by
the total volume, so it moves between -1 and 1: above 0 means buying pressure, below 0 selling pressure.
A candle with no range (high equals low) counts as neutral, and a period with no volume returns 0.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `volume` | `HaasNumberCollection` | Yes | Market volume array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the CMF result.

---

## CMO

```lua
CMO(prices, period)
```

The Chande Momentum Oscillator (CMO) indicates overbought
conditions when it reaches the 50 level and oversold conditions when it reaches −50.
You can also look for signals based on the CMO crossing above and below a signal line
composed of a 9-period moving average of the 20 period CMO. This indicator measures the trend strength. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the CMO result.

---

## COPPOCK

```lua
COPPOCK(prices, roc1, roc2, period)
```

The Coppock Curve (COPPOCK) is a smoothed momentum oscillator developed by Edwin “Sedge” Coppock.
It can help you isolate buying opportunities and exit points. Even though it was originally designed for long-term analysis,
it can be used on intraday, daily or weekly charts and the settings can be adjusted to suit one's style.
The main signals are generated with crosses above and below the zero line. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `roc1` | `number` | Yes | Period length of first ROC. |
| `roc2` | `number` | Yes | Period length of second ROC. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the COPPOCK result.

---

## CORREL

```lua
CORREL(source1, source2, period)
```

The Correlation (CORREL) is a statistical measure that reflects the correlation between two assets. 
In other words, this statistic tells us how closely one security is related to the other. 
Coefficient is above zero when both securities move in the same direction (up or down) and below zero when the two securities move in opposite directions. 
This indicator can also help traders diversify by identifying assets with a low or negative correlation to the market. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `source1` | `HaasNumberCollection` | Yes | First source data. |
| `source2` | `HaasNumberCollection` | Yes | Second source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the CORREL result.

---

## CRSI

```lua
CRSI(prices, rsiPeriod, udPeriod, length)
```

The Connor's RSI (CRSI) is a momentum oscillator created by Larry Connors.
Three components combine to form this momentum oscillator; The RSI, UpDown Length, and Rate-of-Change.
Connors RSI outputs a value between 0 and 100, which is then used to identify short-term overbought
and oversold conditions, or to confirm trends. This indicator is usually plotted to its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `rsiPeriod` | `number` | Yes | RSI period length. |
| `udPeriod` | `number` | Yes | UD period length. |
| `length` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the CRSI result.

---

## DEMA

```lua
DEMA(prices, period)
```

The Double Exponential Moving Average (DEMA) was developed by Patrick Mulloy.
It is used for smoothing price series and attempts to offer a smoothed average with less
lag than a straight exponential moving average (EMA). This indicator is usually plotted directly on a price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the DEMA result.

---

## DONCHIAN

```lua
DONCHIAN(high, low, period)
```

The Donchian Channel (DONCHIAN), developed by Richard Donchian.
Donchian Channel is formed by taking the highest high and the lowest low of the last n periods.
The area between the high and the low is the channel for the period chosen. This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `dynamic`

Returns an array with 3 results arrays. Upper on index 1, middle on index 2 and lower on index 3.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `upper` | `HaasNumberCollection` | Upper band of the channel. |
| 2 | `middle` | `HaasNumberCollection` | Middle band of the channel. |
| 3 | `lower` | `HaasNumberCollection` | Lower band of the channel. |

---

## DPO

```lua
DPO(prices, shortLength, longLength)
```

The Detrended Price Oscillator (DPO) is an indicator
in technical analysis that attempts to eliminate the long-term trends in prices
by using a displaced moving average so it does not react to the most current price action.
This allows the indicator to show intermediate overbought and oversold levels effectively.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `shortLength` | `number` | Yes | Shorter period length. |
| `longLength` | `number` | Yes | Longer period length. |

**Returns:** `HaasNumberCollection`

Returns the DPO result.

---

## DX

```lua
DX(high, low, close, period)
```

The Directional Movement Index (DX) is indicator in technical
analysis which is based on two other Welles Wilder's indicators: negative directional
indicator (-DI) and positive directional indicator (+DI). It was designed to evaluate
the strength of a trend and to define a period of sideways trading. This indicator is usually
plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the DX result.

---

## EMA

```lua
EMA(prices, period)
```

The Exponential Moving Average (EMA) is a weighted moving average
(WMA) that gives more weighting, or importance, to recent price data than the simple moving average (SMA) does.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the EMA result.

---

## FastRSI

```lua
FastRSI(prices, period, signal)
```

The FastRSI is a custom implementation from Haasonline. It uses a custom RSI and EMA calculation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `signal` | `number` | Yes | Signal length. |

**Returns:** `dynamic`

Returns the FastRSI result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `rsi` | `HaasNumberCollection` | Normal RSI result. |
| 2 | `fastRsi` | `HaasNumberCollection` | Fast RSI result. |

---

## FVG

```lua
FVG(high, low, close, [minSize], [mitigation], [useCloses])
```

Fair Value Gap, the three-candle gap of ICT / smart-money trading. With candles A, B and C (oldest to newest), a
bullish gap forms on C when the low of C is above the high of A, and the gap runs from the high of A to the low of C. A
bearish gap forms when the high of C is below the low of A, and runs from the high of C to the low of A. A gap stays open
until price comes back into it (mitigation); traders use open gaps as entry and target levels. Mitigation is strict: price
has to go past the level, and a wick or close landing exactly on it leaves the gap open.
Returns per candle, newest first: direction (1 bullish, -1 bearish, 0 none, the sign convention of CDL()), top and bottom of
the gap that formed on that candle. Also returns the nearest open bullish gap (at or below price) and the nearest open
bearish gap (at or above price), measured from the newest closed close, each with its top, bottom and the time it formed.
Everything is computed from the price arrays on every call, with no saved state, so a backtest and a live bot report the
same gaps; a gap older than the price window is forgotten. Gaps form and are mitigated on closed candles only: when the
arrays end in the unfinished candle (fullCandles = false), that candle is ignored and its outputs are 0. Pass HighPrices(),
LowPrices() and ClosePrices() directly: arrays that were changed lose the candle times, so the formed time is then 0 and
the unfinished candle cannot be recognised.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `minSize` | `number` | No | Ignore gaps narrower than this, as a percentage of the close of candle C. Default is 0 (every gap). |
| `mitigation` | `enum` | No | When a gap counts as filled: FvgMitigationFull (price goes past the far edge, through the whole gap; the default), FvgMitigationMidpoint (past its middle) or FvgMitigationTouch (past the near edge, into the gap). Landing exactly on the level does not count. |
| `useCloses` | `boolean` | No | If true, only closes count towards mitigation. Default is false: wicks (highs and lows) count. |

**Returns:** `dynamic`

Returns the FVG result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `direction` | `HaasNumberCollection` | Per candle: 1 when a bullish gap formed on it, -1 when a bearish gap formed, 0 otherwise. |
| 2 | `top` | `HaasNumberCollection` | Per candle: the top of the gap that formed on it, 0 when none did. |
| 3 | `bottom` | `HaasNumberCollection` | Per candle: the bottom of the gap that formed on it, 0 when none did. |
| 4 | `bullTop` | `number` | Top of the nearest open bullish gap, 0 when there is none. |
| 5 | `bullBottom` | `number` | Bottom of the nearest open bullish gap, 0 when there is none. |
| 6 | `bullTime` | `number` | Unix time of candle C of the nearest open bullish gap (candles are stamped at their close), 0 when there is none. |
| 7 | `bearTop` | `number` | Top of the nearest open bearish gap, 0 when there is none. |
| 8 | `bearBottom` | `number` | Bottom of the nearest open bearish gap, 0 when there is none. |
| 9 | `bearTime` | `number` | Unix time of candle C of the nearest open bearish gap (candles are stamped at their close), 0 when there is none. |

---

## HMA

```lua
HMA(prices, period)
```

The Hull Moving Average (HMA), developed by Alan Hull, is a fast and smooth moving average
that almost removes lag while keeping the line smooth. It is calculated as WMA(2 * WMA(prices, period / 2) - WMA(prices, period), sqrt(period)),
with period / 2 and sqrt(period) rounded down. It is usually plotted on the price chart, and a turn in its direction
or a cross with the price is used as a trend signal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the HMA result.

---

## HT_DCPERIOD

```lua
HT_DCPERIOD(prices)
```

Hilbert Transform - The Dominant Cycle Period (HT_DCPERIOD).
The Hilbert Transform is a technique used to generate inphase and quadrature components
of a de-trended real-valued "analytic-like" signal (such as a Price Series) in order
to analyze variations of the instantaneous phase and amplitude. HTPeriod (or MESA Instantaneous Period)
returns the period of the Dominant Cycle of the analytic signal as generated by the Hilbert Transform.
The Dominant Cycle can be thought of as being the "most likely" period (in the range of 10 to 40)
of a sine function of the Price Series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |

**Returns:** `HaasNumberCollection`

Returns the HT_DCPERIOD result.

---

## HT_DCPHASE

```lua
HT_DCPHASE(prices)
```

Hilbert Transform - The Dominant Cycle Phase (HT_DCPHASE)
The Hilbert Transform is a technique used to generate inphase and quadrature components
of a de-trended real-valued "analytic-like" signal (such as a Price Series) in order
to analyze variations of the instantaneous phase and amplitude. HTDCPhase returns the
Hilbert Transform Phase of the Dominant Cycle. The Dominant Cycle Phase lies in the
range of 0 to 360 degrees.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |

**Returns:** `HaasNumberCollection`

Returns the HT_DCPHASE result.

---

## HT_PHASOR

```lua
HT_PHASOR(prices)
```

Hilbert Transform - The Phasor Components (HT_PHASOR)
The Hilbert Transform is a technique used to generate inphase and quadrature components
of a de-trended real-valued "analytic-like" signal (such as a Price Series) in order
to analyze variations of the instantaneous phase and amplitude.
In-Phase is the Hilbert Transform generated In-Phase component of the input Price Series.
Quadrature is the Hilbert Transform generated Quadrature component of the input Price Series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |

**Returns:** `dynamic`

Returns the HT_PHASOR result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `inPhaseOut` | `HaasNumberCollection` | In-Phase component. |
| 2 | `quadratureOut` | `HaasNumberCollection` | Quadrature component. |

---

## HT_SINE

```lua
HT_SINE(prices)
```

Hilbert Transform - The SineWave (HT_SINE)
The Hilbert Transform is a technique used to generate inphase and quadrature components
of a de-trended real-valued "analytic-like" signal (such as a Price Series) in order
to analyze variations of the instantaneous phase and amplitude. HTDCPhase returns the
Hilbert Transform Phase of the Dominant Cycle. The Dominant Cycle Phase lies in the
range of 0 to 360 degrees.
The Hilbert Transform Sine is just the sine of the DC Phase. 
The Hilbert Transform Lead Sine is just the sine of the DC Phase advanced by 45 degrees.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |

**Returns:** `dynamic`

Returns the HT_SINE result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `sine` | `HaasNumberCollection` | Sine of the DC Phase. |
| 2 | `leadSine` | `HaasNumberCollection` | Lead Sine of the DC Phase advanced by 45 degrees. |

---

## HT_TRENDLINE

```lua
HT_TRENDLINE(prices)
```

Hilbert Transform - The Trend Line (HT_TRENDLINE)
The Hilbert Transform is a technique used to generate inphase and quadrature components
of a de-trended real-valued "analytic-like" signal (such as a Price Series) in order
to analyze variations of the instantaneous phase and amplitude. HTTrendline (or MESA Instantaneous Trendline)
returns the Price Series value after the Dominant Cycle of the analytic signal as generated by the Hilbert
Transform has been removed. The Dominant Cycle can be thought of as being the "most likely" period
(in the range of 10 to 40) of a sine function of the Price Series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |

**Returns:** `HaasNumberCollection`

Returns the HT_TRENDLINE result.

---

## HT_TRENDMODE

```lua
HT_TRENDMODE(prices)
```

Hilbert Transform - The Trend Mode (HT_TRENDMODE).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |

**Returns:** `HaasNumberCollection`

Returns the HT_TRENDMODE result.

---

## ICHIMOKU

```lua
ICHIMOKU(prices, tenkansen, kijunsen, senkouspanb)
```

The Ichimoku Clouds (ICHIMOKU) also known as Ichimoku Kinko Hyo, developed by journalist Goichi Hosoda,
is a versatile indicator that defines support and resistance, identifies trend direction, gauges momentum and provides trading signals.
Ichimoku Kinko Hyo translates into “one look equilibrium chart”. With one look, chartists
can identify the trend and look for potential signals within that trend. Even though the
Ichimoku Cloud may seem complicated when viewed on the price chart, it's actually a rather
straightforward indicator; the concepts are easy to understand and the signals are well-defined.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `tenkansen` | `number` | Yes | Period length for Tenkan-sen. |
| `kijunsen` | `number` | Yes | Period length for Kijun-sen. |
| `senkouspanb` | `number` | Yes | Period length for Senkou Span B. |

**Returns:** `dynamic`

Returns the ICHIMOKU result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `conversion` | `HaasNumberCollection` | The conversion line of the Ichimoku. |
| 2 | `base` | `HaasNumberCollection` | The base line of the Ichimoku. |
| 3 | `spanA` | `HaasNumberCollection` | The leading span of the Ichimoku. |
| 4 | `spanB` | `HaasNumberCollection` | The leading span B of the Ichimoku. |

---

## IMI

```lua
IMI(open, close, period)
```

The Intraday Momentum Index (IMI), developed by Tushar Chande,
combines aspects of candlestick analysis with the relative strength index (RSI). The intraday
indicator was designed to provide investors with a way to find optimal days to buy and sell.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `open` | `HaasNumberCollection` | Yes | Open prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the IMI result.

---

## KAMA

```lua
KAMA(prices, period, [fastest], [slowest])
```

The Kaufman's Adaptive Moving Average (KAMA), developed by Perry Kaufman,
is an intelligent moving average. The powerful trend-following indicator is based on the
Exponential Moving Average (EMA) and is responsive to both trend and volatility.
Like all moving averages, the KAMA can be used to visualize the trend. This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `fastest` | `number` | No | Fastest smoothing period length. |
| `slowest` | `number` | No | Slowest smoothing period length. |

**Returns:** `HaasNumberCollection`

Returns the KAMA result.

---

## KAMA2

```lua
KAMA2(prices, period, [fastest], [slowest])
```

The Kaufman's Adaptive Moving Average (KAMA2), developed by Perry Kaufman,
is an intelligent moving average. The powerful trend-following indicator is based on the
Exponential Moving Average (EMA) and is responsive to both trend and volatility.
Like all moving averages, the KAMA can be used to visualize the trend. This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `fastest` | `number` | No | Fastest smoothing period length. |
| `slowest` | `number` | No | Slowest smoothing period length. |

**Returns:** `HaasNumberCollection`

Returns the KAMA2 result.

---

## KELTNER

```lua
KELTNER(high, low, close, emaPeriod, [atrPeriod], [multiplier])
```

The Keltner Channel (KELTNER), originally developed by Chester Keltner, extended by Linda Bradford Raschke,
uses a volatility-based envelopes set above and below an exponential moving average.
This indicator is similar to Bollinger Bands, which use the standard deviation (STDDEV)
to set the bands. Instead of using the standard deviation, Keltner Channels use
the Average True Range (ATR) to set channel width. The channels are typically
set 2x ATR values above and below the EMA. The exponential
moving average dictates direction and the Average True Range sets channel width.
Keltner Channels are a trend following indicator used to identify reversals with
channel breakouts and channel direction. Channels can also be used to identify
overbought and oversold levels when the market is ranging. This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `emaPeriod` | `number` | Yes | EMA period length. |
| `atrPeriod` | `number` | No | ATR period length. |
| `multiplier` | `number` | No | ATR multiplier. |

**Returns:** `dynamic`

Returns the KELTNER result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `upper` | `HaasNumberCollection` | Upper bands of the KELTNER. |
| 2 | `middle` | `HaasNumberCollection` | Middle bands of the KELTNER. |
| 3 | `lower` | `HaasNumberCollection` | Lower bands of the KELTNER. |

---

## KRI

```lua
KRI(prices, period)
```

Kairi method (KRI) is similar to Momentum according to its application mode.
The oscillator fluctuates around 0 but the fluctuation range is wider. KRI can be used for any time frame.
It is one of the simplest oscillators. When creating the indicator, deviation of a price from its simple
moving average is calculated and the result is shown in percentage of the average.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the KRI result.

---

## KST

```lua
KST(prices, rocPeriod1, rocSmaPeriod1, rocPeriod2, rocSmaPeriod2, rocPeriod3, rocSmaPeriod3, rocPeriod4, rocSmaPeriod4, signalPeriod)
```

Know Sure Thing (KST), developed by Martin Pring, is a momentum oscillator based on the smoothed
Rate-of-Change (ROC) for four different periods. In short, KST measures price momentum for four different price cycles, combining
them into a single momentum oscillator. Like any other unbound momentum oscillator, chartists can use KST to look for divergences, signal
line crossovers, and centerline crossovers. Pring frequently applied trend lines to KST. Although trend line signals do not occur
often, Pring notes that such breaks reinforce signal line crossovers. This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `rocPeriod1` | `number` | Yes | 1st ROC period length. |
| `rocSmaPeriod1` | `number` | Yes | 1st SMA-of-ROC period length. |
| `rocPeriod2` | `number` | Yes | 2nd ROC period length. |
| `rocSmaPeriod2` | `number` | Yes | 2nd SMA-of-ROC period length. |
| `rocPeriod3` | `number` | Yes | 3rd ROC period length. |
| `rocSmaPeriod3` | `number` | Yes | 3rd SMA-of-ROC period length. |
| `rocPeriod4` | `number` | Yes | 4th ROC period length. |
| `rocSmaPeriod4` | `number` | Yes | 4th SMA-of-ROC period length. |
| `signalPeriod` | `number` | Yes | Signal period length. |

**Returns:** `dynamic`

Returns the KST result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `kst` | `HaasNumberCollection` | KST result. |
| 2 | `signal` | `HaasNumberCollection` | Signal result. |

---

## LINEARREG

```lua
LINEARREG(prices, period, [type])
```

The Linear Regression (LINEARREG)
is a trend following indicator that plots a dynamic version of the linear
regression indicator. The concept is to track the trend not using basic
averages or weighted averages – as in the case of moving averages – but
rather by taking the "best fit" line to match the data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `type` | `enum` | No | The type of the Linear Regression. |

**Returns:** `HaasNumberCollection`

Returns the LINEARREG result.

---

## MA

```lua
MA(prices, period, maType)
```

The Moving Averages (MA) combines multiple Moving Averages
in one command. Works well together with the InputMaTypes() command. Supported types are:
'sma', 'ema', 'dema', 'tema', 'trima', 't3', 'mama', 'kama' and 'wma'.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `maType` | `enum` | Yes | The type of Moving Average. |

**Returns:** `HaasNumberCollection`

Returns the MA result.

---

## MACD

```lua
MACD(prices, fastPeriod, slowPeriod, signalPeriod)
```

The Moving Average Convergence Divergence (MACD), developed by ,
is a trend-following momentum indicator that shows the relationship between two moving averages of an asset's price.
The MACD is calculated by subtracting the longer-period Exponential Moving Average (EMA) from the shorter-period EMA.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `fastPeriod` | `number` | Yes | Fast period length. |
| `slowPeriod` | `number` | Yes | Slow period length. |
| `signalPeriod` | `number` | Yes | Signal period length. |

**Returns:** `dynamic`

Returns the MACD result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `macd` | `HaasNumberCollection` | MACD result. |
| 2 | `signal` | `HaasNumberCollection` | Signal result. |
| 3 | `hist` | `HaasNumberCollection` | Histogram result. |

---

## MACDEXT

```lua
MACDEXT(prices, fastPeriod, fastType, slowPeriod, slowType, signalPeriod, signalType)
```

The Moving Average Convergence Divergence [Extended] (MACDEXT) is
the same as MACD, but provides more parameters to fiddle with.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `fastPeriod` | `number` | Yes | Fast period length. |
| `fastType` | `enum` | Yes | Fast MA type. |
| `slowPeriod` | `number` | Yes | Slow period length. |
| `slowType` | `enum` | Yes | Slow MA type. |
| `signalPeriod` | `number` | Yes | Signal period length. |
| `signalType` | `enum` | Yes | Signal MA type. |

**Returns:** `dynamic`

Returns the MACDEXT result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `macd` | `HaasNumberCollection` | MACD result. |
| 2 | `signal` | `HaasNumberCollection` | Signal result. |
| 3 | `hist` | `HaasNumberCollection` | Histogram result. |

---

## MACDFIX

```lua
MACDFIX(prices, signalPeriod)
```

The Moving Average Convergence Divergence [Fixed] (MACDFIX) is
the same as MACD, but uses fixed periods for the fast (12) and slow (26) EMAs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `signalPeriod` | `number` | Yes | Signal period length. |

**Returns:** `dynamic`

Returns the MACDFIX result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `macd` | `HaasNumberCollection` | MACD result. |
| 2 | `signal` | `HaasNumberCollection` | Signal result. |
| 3 | `hist` | `HaasNumberCollection` | Histogram result. |

---

## MAMA

```lua
MAMA(prices, fastlimit, slowlimit)
```

The Mesa Adaptive Moving Average (MAMA) is a trend-following
indicator which adapts to price movement "based on the rate change of phase as measured by the Hilbert Transform Discriminator".
This method of adaptation features a fast and a slow moving average so that the composite moving average swiftly responds to price
changes and holds the average value until the next bar’s close. 
The Averages act as support and resistance areas and the price will tend to react to them.
This makes pullbacks to the MAMA and FAMA suitable with-trend entry areas. This indicator is usually plotted on the price chart.
NOTE: The FastLimit and SlowLimit parameters should be between 0.01 and 0.99.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `fastlimit` | `number` | Yes | Limit for fastest speed (bigger = faster). |
| `slowlimit` | `number` | Yes | Limit for slowest speed (smaller = slower). |

**Returns:** `dynamic`

Returns the MAMA result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `mama` | `HaasNumberCollection` | The MESA Adaptive Moving Average values. |
| 2 | `fama` | `HaasNumberCollection` | The Following Adaptive Moving Average values. |

---

## MAVP

```lua
MAVP(prices, inPeriods, minPeriod, maxPeriod, [maType])
```

The Moving Average Variable Period (MAVP) is a moving average
that adjusts itself based on the period settings given to it. The [inPeriods] array should be the
same length as [prices] array. The Nth period will be used to calculate the Nth data point.
It is essentially the same as changing the period yourself using the MA() command, but using this
command instead, you can use for example the absolute (ABS) CMO output values as the periods:
local periods = Abs(CMO(ClosePrices(), 20)).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `inPeriods` | `HaasNumberCollection` | Yes | Array of period lengths (must be equal length to source data!). |
| `minPeriod` | `number` | Yes | Minimum allowed period (fastest). |
| `maxPeriod` | `number` | Yes | Maximum allowed period (slowest). |
| `maType` | `enum` | No | Type of the Moving Average. |

**Returns:** `HaasNumberCollection`

Returns the MAVP result.

---

## MAXINDEX

```lua
MAXINDEX(prices, period)
```

Max Index (MAXINDEX) will return the index of the
highest high in source data within the given period. You can see this index as the "distance"
to the highest high. To get the highest high value, use this index with the input
array or use GetHigh/GetHighs command instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `number`

Returns the MAXINDEX result.

---

## MEDPRICE

```lua
MEDPRICE(high, low)
```

Median Price (MEDPRICE) indicator is simply the midpoint of market's prices.
The Typical Price and Weighted Close are similar indicators. The Median Price indicator
provides a simple, single-line chart of the market's"average price."
This average price is useful when you want a simpler view of prices.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |

**Returns:** `HaasNumberCollection`

Returns the MEDPRICE result.

---

## MFI

```lua
MFI(high, low, close, volume, period)
```

The Money Flow Index (MFI), developed by Gene Quong and Avrum Soudack,
is an oscillator that uses both price and volume to measure buying and selling pressure.
MFI is also known as volume-weighted RSI. MFI starts with the typical price for each period.
Money flow is positive when the typical price rises (buying pressure) and negative when the
typical price declines (selling pressure). A ratio of positive and negative money flow is
then plugged into an RSI formula to create an oscillator that moves between zero and one hundred.
As a momentum oscillator tied to volume, MFI is best suited to identify reversals and price
extremes with a variety of signals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `volume` | `HaasNumberCollection` | Yes | Market volume array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the MFI result.

---

## MIDPOINT

```lua
MIDPOINT(prices, period)
```

Midpoint price (MIDPOINT) is similar to the
 Midprice (MIDPRICE), except the highest and lowest values are returned from
 the same input field; the source data. Midpoint indicator calculates the highest
 close and lowest close within the look back period and averages
 the two values.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the MIDPOINT result.

---

## MIDPRICE

```lua
MIDPRICE(high, low, period)
```

MidPrice (MIDPRICE) returns the midpoint value from
 two different input fields. The Midprice indicator calculates the
 highest high and lowest low within the look back period and averages
 the two values to return the Midprice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the MIDPRICE result.

---

## MININDEX

```lua
MININDEX(prices, period)
```

Min Index (MININDEX) will return the index of the
lowest low in source data within the given period. You can see this index as the "distance"
to the lowest low. To get the lowest low value, use this index with the input
array or use GetLow/GetLows command instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `number`

Returns the MININDEX result.

---

## MINUSDI

```lua
MINUSDI(high, low, close, period)
```

The Negative Directional indicator (MINUSDI) measures the presence of a
downtrend and is part of the Average Directional Index (ADX). If -DI is sloping upward, it's a sign
that the price downtrend is getting stronger. This indicator is nearly always plotted along with
the Positive Directional indicator (PLUSDI).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the MINUSDI result.

---

## MINUSDM

```lua
MINUSDM(high, low, period)
```

The Negative Directional Movement (MINUSDM) indicator is the basis of
the Negative Directional indicator (MINUSDI).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the MINUSDM result.

---

## MOM

```lua
MOM(prices, period)
```

The Momentum Indicator (MOM) is a leading indicator measuring a
asset's rate-of-change. It compares the current price with the previous price from a number
of periods ago. The ongoing plot forms an oscillator that moves above and below 0.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the MOM result.

---

## NATR

```lua
NATR(high, low, close, period)
```

The Normalized Average True Range (NATR) is the normalized version
of the Average True Range (ATR) indicator.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the NATR result.

---

## OBV

```lua
OBV(prices, volumes)
```

The On-Balance Volume (OBV), developed by Joseph Granville,
is a momentum indicator that uses volume flow to predict changes in asset price.
He believed that when volume increases sharply without a significant change in the asset's price,
the price will eventually jump upward or fall downward.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `volumes` | `HaasNumberCollection` | Yes | Market volume array. |

**Returns:** `HaasNumberCollection`

Returns the OBV result.

---

## PLUSDI

```lua
PLUSDI(high, low, close, period)
```

The Positive Directional indicator (PLUSDI) measures the presence of an
uptrend and is part of the Average Directional Index (ADX). If +DI is sloping upward, it's a sign
that the price uptrend is getting stronger. This indicator is nearly always plotted along with
the Negative Directional indicator (MINUSDI).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the PLUSDI result.

---

## PLUSDM

```lua
PLUSDM(high, low, period)
```

The Positive Directional Movement (PLUSDM) indicator is the basis of
the Negative Directional indicator (PLUSDI).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the PLUSDM result.

---

## PPO

```lua
PPO(prices, fastPeriod, slowPeriod, maType)
```

The Percentage Price Oscillator (PPO) is a momentum oscillator
that measures the difference between two moving averages as a percentage of the larger
moving average. As with its cousin, MACD, the Percentage Price Oscillator is shown with
a signal line, a histogram and a centerline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `fastPeriod` | `number` | Yes | Fast period length. |
| `slowPeriod` | `number` | Yes | Slow period length. |
| `maType` | `enum` | Yes | The type of Moving Average used. |

**Returns:** `HaasNumberCollection`

Returns the PPO result.

---

## RMA

```lua
RMA(prices, period)
```

The Running Moving Average (RMA), also called the Smoothed Moving Average (SMMA) or Wilder's moving average,
is the smoothing J. Welles Wilder used in the RSI and ATR. It is an exponential average with a weight of 1 / period
on the newest price, so it reacts more slowly than an EMA of the same period. The first value is the simple average of
the first period prices, and each value after it is (previous * (period - 1) + price) / period, the same as Pine Script's ta.rma.
WWS() uses the same recurrence but starts from the first price, so the two converge as more prices are added
(the seed's influence decays by (period - 1) / period per bar: about 5% of the starting gap is left after 3 periods).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the RMA result.

---

## ROC

```lua
ROC(prices, period)
```

The Rate-of-Change (ROC) is often used when speaking about momentum,
and it can generally be expressed as a ratio between a change in one variable relative to a
corresponding change in another; graphically, the rate of change is represented by the slope
of a line. The ROC is often illustrated by the Greek letter delta.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ROC result.

---

## ROCP

```lua
ROCP(prices, period)
```

The Rate-of-Change Percentage (ROCP) is an alternative for ROC,
showing the values as percentages rather than absolutes. This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ROCP result.

---

## ROCR

```lua
ROCR(prices, period)
```

The Rate-of-Change Ratio (ROCR) is an alternative for ROC,
showing the values as a ratio rather than absolutes. This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ROCR result.

---

## ROCR100

```lua
ROCR100(prices, period)
```

The Rate-of-Change Ratio 100 Scale (ROCR100) is an alternative for ROC,
showing the values as a ratio rather than absolutes. This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ROCR100 result.

---

## RSI

```lua
RSI(prices, period)
```

The Relative Strength Index (RSI), developed by J. Welles Wilder,
is a momentum oscillator that measures the speed and change of price movements.
The RSI oscillates between zero and 100. Traditionally the RSI is considered
overbought when above 70 and oversold when below 30, but can also be used to confirm
trends. This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the RSI result.

---

## RSI_ALTB

```lua
RSI_ALTB(prices, period)
```

The Relative Strength Index (RSI_ALTB), developed by J. Welles Wilder,
is a momentum oscillator that measures the speed and change of price movements.
The RSI oscillates between zero and 100. Traditionally the RSI is considered
overbought when above 70 and oversold when below 30, but can also be used to confirm
trends. This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the RSI_ALTB result.

---

## RVWAP

```lua
RVWAP(high, low, close, volume, [period], [bandMultiplier], [source])
```

The rolling Volume Weighted Average Price (RVWAP) is the VWAP of the last period candles: the sum of typical
price (high + low + close) / 3 times volume, divided by the sum of volume, over a window that moves with every candle.
Unlike VWAP() it never starts over at 00:00 UTC, so it behaves like a volume-weighted moving average of the typical price.
Optional bands are drawn a number of volume-weighted standard deviations above and below it; with a band multiplier
of 0 the upper and lower outputs equal the RVWAP. A window with no volume uses the plain average of its typical prices.
The optional source array replaces the typical price with any price you choose, for example
RVWAP(HighPrices(), LowPrices(), ClosePrices(), GetVolume(), 20, 0, SourcePrices(ClosePriceSource)) for a close-weighted RVWAP.
The bands and the no-volume fallback then use that source too.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `volume` | `HaasNumberCollection` | Yes | Market volume array. |
| `period` | `number` | No | Candles in the window. Default is 20. |
| `bandMultiplier` | `number` | No | Standard deviations between the RVWAP and each band. Default is 0, no bands. |
| `source` | `HaasNumberCollection` | No | Prices to weight in place of the typical price (high + low + close) / 3, for example SourcePrices(ClosePriceSource). Default is the typical price. |

**Returns:** `dynamic`

Returns the RVWAP result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `rvwap` | `HaasNumberCollection` | The rolling VWAP line. |
| 2 | `upper` | `HaasNumberCollection` | The upper band. Equals the RVWAP when the band multiplier is 0. |
| 3 | `lower` | `HaasNumberCollection` | The lower band. Equals the RVWAP when the band multiplier is 0. |

---

## SAR

```lua
SAR(high, low, acceleration, maxSpeed)
```

The Parabolic Stop-And-Reverse (SAR), developed by Welles Wilder,
refers to a price-and-time-based trading system. Wilder called this the "Parabolic Time/Price System."
SAR stands for "stop and reverse", which is the actual indicator used in the system.
SAR trails price as the trend extends over time. The indicator is below prices as they're rising
and above prices as they're falling. In this regard, the indicator stops and reverses when the price
trend reverses and breaks above or below the indicator.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `acceleration` | `number` | Yes | Acceleration amount. |
| `maxSpeed` | `number` | Yes | Maximum speed. |

**Returns:** `HaasNumberCollection`

Returns the SAR result.

---

## SAREXT

```lua
SAREXT(high, low, startValue, offsetOnReverse, accelInitLong, accelLong, accelMaxLong, accelInitShort, accelShort, accelMaxShort)
```

The Parabolic Stop-And-Reverse [Extended] (SAREXT) is the same indicator as SAR(),
but opens up more parameters for the user to modify.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `startValue` | `number` | Yes | Starting value. |
| `offsetOnReverse` | `number` | Yes | Offset amount on reverse point. |
| `accelInitLong` | `number` | Yes | Initial acceleration for Long position. |
| `accelLong` | `number` | Yes | Acceleration amount for Long position. |
| `accelMaxLong` | `number` | Yes | Maximum acceleration for Long position. |
| `accelInitShort` | `number` | Yes | Initial acceleration for Short position. |
| `accelShort` | `number` | Yes | Acceleration amount for Short position. |
| `accelMaxShort` | `number` | Yes | Maximum acceleration for Short position. |

**Returns:** `HaasNumberCollection`

Returns the SAREXT result.

---

## SlowRSI

```lua
SlowRSI(prices, period, signal)
```

The SlowRSI is a custom implementation from Haasonline. It uses a custom RSI and EMA calculation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `signal` | `number` | Yes | Signal length. |

**Returns:** `dynamic`

Returns the SlowRSI result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `rsi` | `HaasNumberCollection` | Normal RSI result. |
| 2 | `slowRsi` | `HaasNumberCollection` | Slow RSI result. |

---

## SMA

```lua
SMA(prices, period)
```

The Simple Moving Average (SMA) is an arithmetic moving average
calculated by adding recent closing prices and then dividing that by the number of time
periods in the calculation average.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the SMA result.

---

## SMA2

```lua
SMA2(prices, period)
```

The Simple Moving Average (SMA2) is an arithmetic moving average
calculated by adding recent closing prices and then dividing that by the number of time
periods in the calculation average.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the SMA2 result.

---

## SQZMOM

```lua
SQZMOM(high, low, close, [bbLength], [bbMultiplier], [kcLength], [kcMultiplier], [useTrueRange])
```

Squeeze Momentum, the LazyBear version of John Carter's TTM Squeeze. The squeeze is on while the Bollinger
Bands sit inside the Keltner Channel (volatility is compressed) and off once they move outside it again. Momentum is the
linear regression of the close against the middle of the Keltner range, drawn as a histogram: above zero is bullish,
below zero bearish. The usual reading is to wait while the squeeze is on and trade in momentum's direction once it fires.
Returns the momentum and the squeeze state (1 = squeeze on, -1 = squeeze off, 0 = neither).
Defaults: BB 20 / 2.0, KC 20 / 1.5, true range on. LazyBear's TradingView script applies the KC multiplier to the bands
as well; set the BB multiplier to 1.5 to match it exactly.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `bbLength` | `number` | No | Bollinger Bands length. Default is 20. |
| `bbMultiplier` | `number` | No | Bollinger Bands standard deviation multiplier. Default is 2. |
| `kcLength` | `number` | No | Keltner Channel length, also the momentum length. Default is 20. |
| `kcMultiplier` | `number` | No | Keltner Channel range multiplier. Default is 1.5. |
| `useTrueRange` | `boolean` | No | Use the true range for the Keltner Channel (true) or high minus low (false). Default is true. |

**Returns:** `dynamic`

Returns the SQZMOM result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `momentum` | `HaasNumberCollection` | The momentum histogram values. |
| 2 | `squeeze` | `HaasNumberCollection` | The squeeze state: 1 = on, -1 = off, 0 = neither. |

---

## SSTOCH

```lua
SSTOCH(prices, period)
```

The Simple Stochastic (SSTOCH)

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the SSTOCH result.

---

## STC

```lua
STC(prices, [fastPeriod], [slowPeriod], [cycle], [factor])
```

The Schaff Trend Cycle (STC), developed by Doug Schaff, runs the MACD through two smoothed stochastic
passes, so it turns earlier than the MACD and moves between 0 and 100. Readings below 25 are usually treated as oversold
and above 75 as overbought; a turn up from below 25 or down from above 75 is the common signal.
EasySTC does not wait for the turn: it signals long for as long as the STC is below its buy level and short for as long
as it is above its sell level (the GetBuySellLevelSignal() template).
Defaults: fast period 23, slow period 50, cycle 10, factor 0.5.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `fastPeriod` | `number` | No | Period of the fast EMA of the MACD. Default is 23. |
| `slowPeriod` | `number` | No | Period of the slow EMA of the MACD. Default is 50. |
| `cycle` | `number` | No | Length of the stochastic window (the cycle). Default is 10. |
| `factor` | `number` | No | Smoothing factor of each stochastic pass, above 0 and at most 1. Default is 0.5. |

**Returns:** `HaasNumberCollection`

Returns the STC result.

---

## STDDEV

```lua
STDDEV(prices, period, deviation)
```

The Standard Deviation (STDDEV) is an indicator that measures
the size of recent price moves of an asset, to predict how volatile the price may be in
future. It can help you decide whether the volatility of the price is likely to increase
or decrease.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `deviation` | `number` | Yes | Amount of deviation. |

**Returns:** `HaasNumberCollection`

Returns the STDDEV result.

---

## STOCH

```lua
STOCH(high, low, close, fastK, slowK, slowD)
```

The Stochastic Oscillator [Full] (STOCH), developed by Dr. George Lane,
is a momentum indicator that uses support and resistance levels. The term stochastic
refers to the point of a current price in relation to its price range over a period of time.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `fastK` | `number` | Yes | Fast %K period length. |
| `slowK` | `number` | Yes | Slow %K period length. |
| `slowD` | `number` | Yes | Slow %D period length. |

**Returns:** `dynamic`

Returns the STOCH result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `slowK` | `HaasNumberCollection` | The %K line. |
| 2 | `slowD` | `HaasNumberCollection` | The %D line. |

---

## STOCHF

```lua
STOCHF(high, low, close, fastK, fastD, maType)
```

The Stochastic Oscillator [Fast] (STOCHF).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `fastK` | `number` | Yes | Fast %K period length. |
| `fastD` | `number` | Yes | Fast %D period length. |
| `maType` | `enum` | Yes | MA type. |

**Returns:** `dynamic`

Returns the STOCHF result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `fastK` | `HaasNumberCollection` | The %K line. |
| 2 | `fastD` | `HaasNumberCollection` | The %D line. |

---

## STOCHRSI

```lua
STOCHRSI(prices, rsiPeriod, fastK, fastD, maType)
```

The Stochastic-RSI (STOCHRSI) is essentially an indicator of an indicator.
The Stochastic RSI is an oscillator that calculates a value between 0 and 1 which is
then plotted as a line. This indicator is primarily used for identifying overbought and oversold conditions.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `rsiPeriod` | `number` | Yes | Period length. |
| `fastK` | `number` | Yes | Fast %K period length. |
| `fastD` | `number` | Yes | Fast %D period length. |
| `maType` | `enum` | Yes | The type of Moving Average. |

**Returns:** `dynamic`

Returns the STOCHRSI result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `fastK` | `HaasNumberCollection` | The %K line. |
| 2 | `fastD` | `HaasNumberCollection` | The %D line. |

---

## SUPERSMOOTHER

```lua
SUPERSMOOTHER(prices, [period])
```

John Ehlers' Super Smoother is a two-pole low-pass filter: it removes the price swings shorter than the
period while adding much less lag than a moving average of the same length. With a = exp(-1.414 * pi / period),
c2 = 2 * a * cos(1.414 * pi / period), c3 = -(a^2) and c1 = 1 - c2 - c3, each value is
c1 * (price + previous price) / 2 + c2 * previous value + c3 * the value before that.
The first two values start from the price itself, and those two are not returned.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | No | Period length, the shortest swing that is kept. Default is 10. |

**Returns:** `HaasNumberCollection`

Returns the SUPERSMOOTHER result.

---

## SUPERTREND

```lua
SUPERTREND(high, low, close, [atrPeriod], [multiplier])
```

SuperTrend is a trend-following overlay built on the Average True Range (ATR). It draws a line a set
number of ATRs below price while the trend is up and above price while it is down. The line only moves in the
trend's direction, and the trend flips when a candle closes through it. Most traders use it as a trailing stop
or trend filter: long while price is above the line, short while it is below.
Returns the SuperTrend line and the direction (1 for up, -1 for down). The ATR uses Wilder's smoothing, as in ATR().
Porting from Pine Script: ta.supertrend's direction is the opposite (-1 for up, 1 for down), so flip any check on it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `atrPeriod` | `number` | No | ATR period length. Default is 10. |
| `multiplier` | `number` | No | ATR multiplier. Default is 3. |

**Returns:** `dynamic`

Returns the SUPERTREND result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `supertrend` | `HaasNumberCollection` | The SuperTrend line. |
| 2 | `direction` | `HaasNumberCollection` | The trend direction: 1 for up, -1 for down (the opposite of Pine's ta.supertrend). |

---

## T3

```lua
T3(prices, period, vFactor)
```

The Triple Exponential Moving Average (T3), developed by Tim Tillson,
attempts to offers a moving average with better smoothing than traditional exponential moving average.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `vFactor` | `number` | Yes | Volume factor between 0 and 1. |

**Returns:** `HaasNumberCollection`

Returns the T3 result.

---

## TEMA

```lua
TEMA(prices, period)
```

The Triple Exponential Moving Average (TEMA), developed by Patrick Mulloy,
offers a moving average with less lag then traditional exponential moving average.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the TEMA result.

---

## TRANGE

```lua
TRANGE(high, low, close)
```

The True Range (TRANGE) developed by J. Welles Wilder,
is a technical analysis volatility indicator. The indicator does not provide an
indication of price trend, simply the degree of price volatility.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |

**Returns:** `HaasNumberCollection`

Returns the TRANGE result.

---

## TRIMA

```lua
TRIMA(prices, period)
```

The Triangular Moving Average (TRIMA) is similar to other
moving averages in that it shows the average (or mean) price over a specified number
of data points (usually a number of price bars). However, the triangular moving average
differs in that it is double smoothed — which also means it is averaged twice.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the TRIMA result.

---

## TRIX

```lua
TRIX(prices, period)
```

TRIX is a momentum oscillator that displays the percent rate of change of a triple exponentially smoothed moving average.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the TRIX result.

---

## TSF

```lua
TSF(prices, period)
```

Time Series Forecast (TSF) is a linear
 regression calculation that plots each bar’s current regression
 value using the least square fit method. This indicator is sometimes
 referred to as a moving linear regression similar to a moving average.
 For example, the TSF value that covers 10 days will have the same
 value as a 10-day Time Series Forecast. This differs slightly from
 the Linear Regression indicator in that the Linear Regression indicator
 does not add the slope to the ending value of the regression line.
This indicator is usually plotted on the price chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the TSF result.

---

## TSI

```lua
TSI(prices, periodA, periodB)
```

The True Strength Index (TSI) is a momentum oscillator based on a double smoothing of price changes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `periodA` | `number` | Yes | First smoothing period length. |
| `periodB` | `number` | Yes | Second smoothing period length. |

**Returns:** `HaasNumberCollection`

Returns the TSI result.

---

## TYPPRICE

```lua
TYPPRICE(high, low, close)
```

Typical Price (TYPPRICE) is simply an average of asset's price.
The Median Price (MEDPRICE) and Weighted Close Price (WCLPRICE) are similar indicators.
The Typical Price indicator provides a simple, single-line plot of the asset's average price.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |

**Returns:** `HaasNumberCollection`

Returns the TYPPRICE result.

---

## UDRSI

```lua
UDRSI(prices, period)
```

The UpDown RSI (UDRSI) is an RSI Based Indicator that uses
an alternative formula to calculate the momentum oscillator. This Indicator works exactly like
RSI but instead of determining this from the difference in price, it is calculated by what
is called trend stepping. Trend stepping basically measures the closing price of a range of
candles and when the price of one candle is lower than the next, it is calculated as 1 price
step up. Because of this alternative calculation of Relative Strength Index, Up Down RSI
produces some unique Trade Signals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the UDRSI result.

---

## ULTOSC

```lua
ULTOSC(high, low, close, periodA, periodB, periodC)
```

The Ultimate Oscillator (ULTOSC), developed by Larry Williams,
is a momentum oscillator designed to capture momentum across three different timeframes.
The multiple timeframe objective seeks to avoid the pitfalls of other oscillators. Many
momentum oscillators surge at the beginning of a strong advance, only to form a bearish
divergence as the advance continues. This is because they are stuck with one timeframe.
The Ultimate Oscillator attempts to correct this fault by incorporating longer timeframes
into the basic formula. Williams identified a buy signal a based on a bullish divergence
and a sell signal based on a bearish divergence.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `periodA` | `number` | Yes | Fast period length. |
| `periodB` | `number` | Yes | Mid period length. |
| `periodC` | `number` | Yes | Slow period length. |

**Returns:** `HaasNumberCollection`

Returns the ULTOSC result.

---

## VAR

```lua
VAR(prices, period, deviation)
```

Variance (VAR), developed by Dr. Rene Koch,
is the variance ratio indicator that measures the degree of mean reversion or
trendiness in a time series. It is an easy and fast way to detect whether
a price series is trending, mean reverting or following a random walk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `deviation` | `number` | Yes | The amount of deviation. |

**Returns:** `HaasNumberCollection`

Returns the VAR result.

---

## VWAP

```lua
VWAP(high, low, close, volume, [bandMultiplier], [source])
```

The Volume Weighted Average Price (VWAP) is the average price paid during the day, weighted by volume:
the running sum of typical price (high + low + close) / 3 times volume, divided by the running sum of volume.
Crypto trades around the clock, so this VWAP starts over every day at 00:00 UTC, which is what most exchanges show.
A candle belongs to the UTC day it opened in. On daily and longer intervals every candle is its own day, so the VWAP
equals that candle's typical price. Optional bands are drawn a number of volume-weighted standard deviations above and
below the VWAP; with a band multiplier of 0 the upper and lower outputs equal the VWAP.
The oldest day in the data is left out when the data starts after that day's 00:00, because its VWAP would be missing
the start of the day; the current day is always returned. A day with no volume so far uses the candle's typical price.
The price history reaches back at most 1000 candles, so on 1-minute candles the start of the day is out of reach from
about 16:40 UTC, and until the next day starts the VWAP covers only the newest 1000 candles.
Pass price arrays straight from the price commands (HighPrices(), GetVolume() and so on), which carry each candle's time.
The optional source array replaces the typical price with any price you choose, for example
VWAP(HighPrices(), LowPrices(), ClosePrices(), GetVolume(), 0, SourcePrices(ClosePriceSource)) for a close-weighted VWAP.
The bands and the no-volume fallback then use that source too. Candle times still come from high.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `volume` | `HaasNumberCollection` | Yes | Market volume array. |
| `bandMultiplier` | `number` | No | Standard deviations between the VWAP and each band. Default is 0, no bands. |
| `source` | `HaasNumberCollection` | No | Prices to weight in place of the typical price (high + low + close) / 3, for example SourcePrices(ClosePriceSource). Default is the typical price. |

**Returns:** `dynamic`

Returns the VWAP result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `vwap` | `HaasNumberCollection` | The VWAP line. |
| 2 | `upper` | `HaasNumberCollection` | The upper band. Equals the VWAP when the band multiplier is 0. |
| 3 | `lower` | `HaasNumberCollection` | The lower band. Equals the VWAP when the band multiplier is 0. |

---

## VWMA

```lua
VWMA(prices, volume, period)
```

The Volume Weighted Moving Average (VWMA) averages prices over a period like a simple moving average,
but weights every candle by its volume, so candles that traded more count for more. When volume rises
with a move the VWMA follows price more closely than the SMA of the same period; a gap between the two
shows where the volume was. A window with no volume at all falls back to the plain average of its prices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Prices array, usually the close prices. |
| `volume` | `HaasNumberCollection` | Yes | Market volume array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the VWMA result.

---

## WAVETREND

```lua
WAVETREND(prices, [channelLength], [averageLength], [signalLength])
```

WaveTrend, LazyBear's port of the WaveTrend oscillator. It measures how far the typical price (hlc3) sits from
its own EMA, relative to the EMA of that distance, then smooths the result. WT1 is the oscillator and WT2 a 4-period SMA
of it. Readings above 53 to 60 are usually treated as overbought and below -53 to -60 as oversold; WT1 crossing WT2 inside
those zones is the common signal.
Returns WT1 and WT2. Defaults: channel length 10, average length 21, signal length 4. The EMAs are seeded with the SMA
of their first values, as EMA() is; TradingView seeds them with the first value, so the first few hundred candles differ
slightly until both converge.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data, usually HLCPrices() (the typical price). |
| `channelLength` | `number` | No | Channel length (n1). Default is 10. |
| `averageLength` | `number` | No | Average length (n2). Default is 21. |
| `signalLength` | `number` | No | SMA length of WT2. Default is 4. |

**Returns:** `dynamic`

Returns the WAVETREND result.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `wt1` | `HaasNumberCollection` | The WaveTrend oscillator (WT1). |
| 2 | `wt2` | `HaasNumberCollection` | The signal line (WT2), an SMA of WT1. |

---

## WCLPRICE

```lua
WCLPRICE(high, low, close)
```

Weighted Close Price (WCLPRICE) is simply an average of an asset's price.
It gets its name from the fact that extra weight is given to the closing price.
The Median Price (MEDPRICE) and Typical Price (TYPPRICE) are similar indicators.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |

**Returns:** `HaasNumberCollection`

Returns the WCLPRICE result.

---

## WILLR

```lua
WILLR(high, low, close, period)
```

Williams %R (WILLR), also known as the Williams Percent Range,
is a type of momentum indicator that moves between 0 and -100 and measures overbought
and oversold levels. The Williams %R may be used to find entry and exit points in the market.
This indicator is usually plotted on its own chart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `high` | `HaasNumberCollection` | Yes | High prices array. |
| `low` | `HaasNumberCollection` | Yes | Low prices array. |
| `close` | `HaasNumberCollection` | Yes | Close prices array. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the WILLR result.

---

## WiMA

```lua
WiMA(prices, period)
```

Wilder Moving Average (WiMA), also called Wilder's Smoothed Moving Average,
is similar to the Exponential Moving Average. Compared to other moving averages,
Wilder's MA responds more slowly to price changes, where an n-period Wilder MA gives
similar values to a 2n- period EMA. For example, a 14-period EMA has almost the
same values as a 7-period Wilder MA.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the WiMA result.

---

## WMA

```lua
WMA(prices, period)
```

The Weighted Moving Average (WMA) puts more weight on recent
data and less on past data. This is done by multiplying each bar's price by
a weighting factor. Because of its unique calculation, WMA will follow prices
more closely than a corresponding Simple Moving Average.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the WMA result.

---

## WWS

```lua
WWS(prices, period)
```

Welles Wilder's Smoothing (WWS), developed by J. Welles Wilder, Jr. and
is part of the Wilder's RSI indicator implementation. This indicator smooths price
movements to help you identify and spot bullish and bearish trends.
This indicator is usually plotted on the price chart.
It is the same recurrence as RMA(), (previous * (period - 1) + price) / period, but starts from the first price
instead of the simple average of the first period prices. Use RMA() to match Pine Script's ta.rma exactly.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the WWS result.

---

## ZLEMA

```lua
ZLEMA(prices, period)
```

The Zero-Lag Exponential Moving Average (ZLEMA), developed by John Ehlers and Ric Way.
As is the case with the double exponential moving average (DEMA) and the triple exponential moving average (TEMA)
and as indicated by the name, the aim is to eliminate the inherent lag associated to all trend following
indicators which average a price over time. The idea is do a regular exponential moving average (EMA) calculation
but on a de-lagged data instead of doing it on the regular data. Data is de-lagged by removing the data from "lag"
days ago thus removing (or attempting to) the cumulative effect of the moving average.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |

**Returns:** `HaasNumberCollection`

Returns the ZLEMA result.

---

## ZLMA

```lua
ZLMA(prices, period, [maType], [maPeriod1], [maPeriod2])
```

The Zero Lag Moving Average (ZLMA) is the same as ZLEMA, but opens up the possibility to change the
type of the moving average. The idea is do a regular moving average (MA) calculation but on a de-lagged data instead of doing
it on the regular data. Data is de-lagged by removing the data from "lag" days ago thus removing (or attempting to) the
cumulative effect of the moving average.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `prices` | `HaasNumberCollection` | Yes | Source data. |
| `period` | `number` | Yes | Period length. |
| `maType` | `enum` | No | The type of Moving Average. |
| `maPeriod1` | `number` | No | Additional parameter used with 'kama' and 'mama' types. (1) |
| `maPeriod2` | `number` | No | Additional parameter used with 'kama' and 'mama' types. (2) |

**Returns:** `dynamic`

Returns the ZLMA result in an array.

**Container fields** (accessible by name or 1-based index):

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 1 | `ma1` | `HaasNumberCollection` | MA1 result. |
| 2 | `ma2` | `HaasNumberCollection` | MA2 result. |

---


# Technical Analysis Helpers

## CrossOver

```lua
CrossOver(value1, value2)
```

Checks if a crossover occurs between value1 and value2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `value1` | `number|table` | Yes | Source value(s) 1. |
| `value2` | `number|table` | Yes | Source value(s) 2. |

**Returns:** `boolean`

Returns true if a crossover occurs between value1 and value2. Otherwise false.

---

## CrossOverSince

```lua
CrossOverSince(value1, value2)
```

Calculates the number of ticks since the last crossover.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `value1` | `number|table` | Yes | Source value(s) 1. |
| `value2` | `number|table` | Yes | Source value(s) 2. |

**Returns:** `number`

Returns the number of ticks since the last crossover, using the same rule as CrossOver (the older bar may touch the other value, <=). A return value of 1 represents the crossover happening 'now'. Returns 999 when no crossover is found.

---

## CrossUnder

```lua
CrossUnder(value1, value2)
```

Checks if a crossunder occurs between value1 and value2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `value1` | `number|table` | Yes | Source value(s) 1. |
| `value2` | `number|table` | Yes | Source value(s) 2. |

**Returns:** `boolean`

Returns true if a crossunder occurs between value1 and value2. Otherwise false.

---

## CrossUnderSince

```lua
CrossUnderSince(value1, value2)
```

Calculates the number of ticks since the last crossunder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `value1` | `number|table` | Yes | Source value(s) 1. |
| `value2` | `number|table` | Yes | Source value(s) 2. |

**Returns:** `number`

Returns the number of ticks since the last crossunder, using the same rule as CrossUnder (the older bar may touch the other value, >=). A return value of 1 represents the crossunder happening 'now'. Returns 999 when no crossunder is found.

---

## GetSwing

```lua
GetSwing(input1, input2)
```

Calculates the amount of swing in percentages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `input1` | `number|table` | Yes | Source value(s) 1. |
| `input2` | `number|table` | Yes | Source value(s) 2. |

**Returns:** `HaasNumberCollection`

Returns the amount of swing in percentages.

---

## IsFalling

```lua
IsFalling(array, lookback)
```

Checks if the values are decreasing towards the newest within the lookback period.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `array` | `HaasNumberCollection` | Yes | Source values. |
| `lookback` | `number` | Yes | Lookback value. |

**Returns:** `boolean`

Returns true if the values are decreasing towards the newest within the lookback period. Otherwise false.

---

## IsFallingSince

```lua
IsFallingSince(array, lookback)
```

Counts the number of falling ticks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `array` | `HaasNumberCollection` | Yes | Source values. |
| `lookback` | `number` | Yes | Lookback value. |

**Returns:** `number`

Returns the number of ticks the data is falling.

---

## IsRising

```lua
IsRising(array, lookback)
```

Checks if the values are increasing towards the newest within the lookback period.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `array` | `HaasNumberCollection` | Yes | Source values. |
| `lookback` | `number` | Yes | Lookback value. |

**Returns:** `boolean`

Returns true if the values are increasing towards the newest within the lookback period. Otherwise false.

---

## IsRisingSince

```lua
IsRisingSince(array, lookback)
```

Counts the number of rising ticks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `array` | `HaasNumberCollection` | Yes | Source values. |
| `lookback` | `number` | Yes | Lookback value. |

**Returns:** `number`

Returns the number of ticks the data is rising.

---


*Auto-generated from HaasScript source code.*
