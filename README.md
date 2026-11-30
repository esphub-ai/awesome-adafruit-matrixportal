# awesome-adafruit-matrixportal

EspHub projects and firmware examples for Adafruit MatrixPortal ESP32 series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/matrixportal-s3` | Adafruit MatrixPortal S3 | `esp32s3` | 8 MB (Quad) | Quad |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `rgb-blink` | MatrixPortal S3 RGB Blink | `adafruit/matrixportal-s3` | `98880689-c233-4ac2-a26b-fb715ef0beb4` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```
