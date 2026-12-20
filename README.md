> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Cryptoformat

[![npm version](https://badge.fury.io/js/%40coingecko%2Fcryptoformat.svg)](https://badge.fury.io/js/%40coingecko%2Fcryptoformat)
[![Build Status](https://travis-ci.org/coingecko/cryptoformat.svg?branch=master)](https://travis-ci.org/coingecko/cryptoformat)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

CoinGecko (<https://www.coingecko.com>) uses `cryptoformat` to format cryptocurrency and fiat values.

Altcoins can often be worth far less than \$0.01 USD, so we need to format these values with more decimal places to avoid losing important information.

`cryptoformat` also aims to handle different locales and currency formatting by relying on the browser's [`Intl.NumberFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat). If the browser does not support `Intl.NumberFormat`, `cryptoformat` provides a basic fallback for displaying currencies.

## Install

```
npm i @coingecko/cryptoformat
```

## Usage

```js
import { formatCurrency } from "@coingecko/cryptoformat";

formatCurrency(123, "USD", "en");
// "$123.00"

formatCurrency(0.00123, "USD", "en");
// "$0.00123000"

// Provide raw = true to remove formatting and symbol
formatCurrency(0.00123, "USD", "en", true);
// "0.00123000"

formatCurrency(123400, "IDR", "id");
// "Rp123.400"

formatCurrency(123400, "EUR", "de");
// "123.400 €"

// Provide noDecimal = true to explicitly remove decimal for numbers above > 1.0
formatCurrency(4000.23, "USD", "en", false, true);
// "$4,000"

// Provide number of decimal places or significant figures
formatCurrency(1.234, "USD", "en", false, { decimalPlaces: 2 });
// "$1.23"

formatCurrency(1234, "USD", "en", false, { significantFigures: 2 });
// "$1,200"

// Provide number of significant figures only up to specified number of decimal places 
formatCurrency(0.1234, "USD", "en", false, { decimalPlaces: 2, significantFigures: 3 });
// "$0.12"

```

`cryptoformat` tries to cache formatters internally for reuse. If the same locale and currency are used, the cached formatter is reused.

## Known Issues

1. `Intl.NumberFormat` does not always behave consistently across browsers. `cryptoformat` applies some manual overrides to ensure that, for example, "MYR123.00" is displayed as "RM123.00".
2. Country detection for locales is quite difficult, e.g. "en-MY", so `cryptoformat` does not attempt country sniffing. It is the caller's responsibility to provide that information when possible. Providing only "en" should also work for the most part, but not perfectly: users in different regions may expect different formatting for the same language.

## Development

### Deployment

```
npm run build && npm run submit
```

### File Structure

```
|- lib
    |- index.js (Build with babel)
|- src
    - index.js (Main Code)
    - index.d.ts (Types for TypeScript)
    - test.js (Test with Jest)
```

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
