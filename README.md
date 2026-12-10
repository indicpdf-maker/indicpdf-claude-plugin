# IndicPDF for Claude

This plugin connects Claude to [IndicPDF](https://www.indicpdf.in), a document
service for Indian languages, and teaches Claude when to use it.

With it, Claude can:

- convert Word files, PDFs and PageMaker files typed in old Indian fonts
  (Kruti Dev, DevLys, Chanakya, Anu, Nudi, Bamini, SutonnyMJ, Shree-Lipi,
  Akruti and others) to editable Unicode Word files;
- turn Indian-language PDFs, scanned or not, into editable Word files with the
  layout kept;
- write the same text in another Indian script;
- read scans and photos of pages with OCR;
- translate documents between English and Indian languages;
- write Unicode text in an old font for Adobe PageMaker;
- say what a document is (language, font, scanned or not) before converting it;
- check a book's PDF, Word or EPUB file against the upload rules of Kindle
  (KDP), Google Play Books and print-on-demand services (IngramSpark, Lulu,
  BookVault, Pothi) before it is published, page by page. The file is not
  changed, and the platform makes the final decision.

## Outside AI services

Two tools can pass a page or text to another company's AI model, which then
writes that part of the answer:

- **Reading scans and photos (`ocr_document`)**: the page image is read by
  Google Cloud Vision (run by Google) or by Sarvam AI's document reader (run by
  Sarvam AI, an Indian company). Sarvam AI reads first in Urdu, Konkani,
  Maithili, Dogri, Sindhi, Manipuri, Kashmiri, Bodo and Santali, and steps in
  for other languages when Google could not read a page.
- **Translation (`translate_document`)**: the text is translated by Google
  Cloud Translation (run by Google) or by Sarvam AI's translation model (run by
  Sarvam AI). The translation is made by a machine and should be reviewed
  before official use.

When a scan's language is left on Auto and its letters do not settle it, up to
the first 2,000 characters read from it can be sent to Sarvam AI's language
detection. These services are used only for a signed-in IndicPDF account that
has accepted the notice shown before its first upload. Without an account, or
before the notice is accepted, scanned pages are read by IndicPDF's own reader
on its own server, and nothing is sent to these services. Only
the page images or text needed are sent: never the file's name, your name or
your e-mail address.

PDF to Word, and the old-font tool for a PDF of up to 30 pages, can send the
PDF to Adobe PDF Services (run by Adobe) to lay out the Word file; the text in
it is IndicPDF's own reading, and scans and other Indian-language documents
are never sent to Adobe. Details, including each company's terms, are in the
[privacy policy](https://www.indicpdf.in/privacy).

## Setup

Install the plugin, then connect IndicPDF when Claude asks, signing in with
your IndicPDF account. An account is free at
[indicpdf.in](https://www.indicpdf.in/register).

## Costs

Conversions use the same free allowance and credits as the website. Past the
free allowance, Claude tells you the price and converts only if you agree.
Credits are bought on indicpdf.in.

## Privacy and support

Files are stored encrypted and deleted within 4 hours. See the
[privacy policy](https://www.indicpdf.in/privacy) and the
[connector documentation](https://www.indicpdf.in/connectors). Support:
contact@indicpdf.in.
