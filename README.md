# Interpolated Material Colors

> Material Colors with infinite shade!

## Install

```bash
npm install @dldc/material-colors
```

## Usage

```ts
import {
  InterpolatedMaterialColors,
  MaterialColors,
} from "@dldc/material-colors";

InterpolatedMaterialColors.red(500); // "#F44336"
InterpolatedMaterialColors.red(710); // interpolated shade
MaterialColors.blue; // [[50, "#E3F2FD"], ..., [900, "#0D47A1"]]
```
