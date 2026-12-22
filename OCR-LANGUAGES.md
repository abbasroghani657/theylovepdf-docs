# OCR Supported Languages — TheyLovePDF

TheyLovePDF uses **Tesseract 5** running on dedicated processing servers to extract text from scanned PDFs and image-based documents.

## Dedicated Language Tools
- **English & Multilingual OCR:** [theylovepdf.com/tools/ocr-pdf](https://www.theylovepdf.com/tools/ocr-pdf)
- **Urdu OCR (RTL / Nastaliq):** [theylovepdf.com/tools/urdu-ocr-pdf](https://www.theylovepdf.com/tools/urdu-ocr-pdf)
- **Arabic OCR (RTL):** [theylovepdf.com/tools/arabic-ocr-pdf](https://www.theylovepdf.com/tools/arabic-ocr-pdf)
- **Hindi OCR (Devanagari):** [theylovepdf.com/tools/hindi-ocr-pdf](https://www.theylovepdf.com/tools/hindi-ocr-pdf)
- **Persian / Farsi OCR (RTL):** [theylovepdf.com/tools/persian-ocr-pdf](https://www.theylovepdf.com/tools/persian-ocr-pdf)

## Practical Tips for Higher Accuracy
1. Scan at **200–300 DPI** when possible — low-resolution WhatsApp screenshots reduce accuracy on Nastaliq and small serif fonts.
2. Select the **exact primary script** (e.g., Urdu instead of auto/English) before running OCR.
3. Keep scans upright and flat; crop heavy black binder borders if present.
4. File size limits: **10 MB** per request on Free, **100 MB** on Pro (OCR rasterizes every page in memory).

## Availability Note
The language selector in the OCR tool dynamically queries installed Tesseract language packs on the live server so you only see packs ready to execute.
