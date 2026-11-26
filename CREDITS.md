# Créditos

O I HATE PDF é basicamente uma interface e uma orquestração em volta destes projetos. Todo o crédito do trabalho pesado é deles.

## Motores de PDF, conversão e OCR

| Projeto | Papel aqui | Licença |
|---|---|---|
| [Ghostscript](https://www.ghostscript.com/), da Artifex | Compressão, Modo Xerox, renderização | **AGPL-3.0** (ou comercial) |
| [PyMuPDF](https://github.com/pymupdf/PyMuPDF), da Artifex | Editor, Tarja Preta, OCR, texto, Excel e ferramentas avulsas | **AGPL-3.0** (ou comercial) |
| [pdf2docx](https://github.com/ArtifexSoftware/pdf2docx) | PDF → Word com parágrafos e tabelas reais | MIT |
| [pikepdf](https://github.com/pikepdf/pikepdf), sobre o [QPDF](https://github.com/qpdf/qpdf) | Juntar, otimização sem perdas, senhas | MPL-2.0 / Apache-2.0 |
| [LibreOffice](https://www.libreoffice.org/) | Word → PDF | MPL-2.0 |
| [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) | OCR (PDF pesquisável, texto de digitalizados) | Apache-2.0 |
| [Poppler](https://poppler.freedesktop.org/) (`pdftoppm`, `pdfinfo`) | PDF → imagem, informações das páginas | GPL-2.0 / GPL-3.0 |
| [ImageMagick](https://imagemagick.org/) | Conversões de imagem e imagem → PDF | ImageMagick License |
| [openpyxl](https://foss.heptapod.net/openpyxl/openpyxl) | Geração do `.xlsx` | MIT |
| [langdetect](https://github.com/Mimino666/langdetect) | Idioma do documento Word gerado | Apache-2.0 |
| [Info-ZIP](https://infozip.sourceforge.net/) | Empacotar várias saídas | Info-ZIP License |

Os programas GPL e AGPL rodam como processos separados (Ghostscript, Poppler) ou como bibliotecas importadas (PyMuPDF). Veja a seção **Licença** do [README](README.md) sobre o que isso implica.

## Servidor web

| Projeto | Licença |
|---|---|
| [Node.js](https://nodejs.org/) | MIT |
| [Express](https://github.com/expressjs/express) | MIT |
| [Multer](https://github.com/expressjs/multer) | MIT |

## Fontes

- **[Google Fonts](https://github.com/google/fonts)**: 36 famílias de fontes livres (Inter, Lato, Montserrat, Merriweather, EB Garamond, JetBrains Mono, Caveat, Great Vibes, entre outras), sob OFL 1.1, Apache 2.0 e Ubuntu Font Licence. As licenças de cada família estão em [`public/fonts/licenses/`](public/fonts/licenses/).
- **[Liberation Fonts](https://github.com/liberationfonts/liberation-fonts)** (Red Hat): equivalentes métricas de Arial, Times New Roman e Courier New. OFL 1.1.
- **Carlito** e **Caladea** (Google / Huerta Tipográfica): equivalentes métricas de Calibri e Cambria. OFL 1.1 e Apache 2.0.
- **[DejaVu](https://dejavu-fonts.github.io/)**: licença Bitstream Vera / DejaVu.

## Inspiração

- **[Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)** (MIT): a lista de ferramentas avulsas e a ideia do editor de texto do PDF vieram de lá. Tudo foi reimplementado do zero com PyMuPDF, pikepdf e Tesseract, sem copiar código.
- O nome é uma brincadeira com os sites de PDF "amorosos". Não há nenhuma relação com eles.

---

O código próprio deste repositório é MIT ([LICENSE](LICENSE)); cada projeto acima segue a sua licença. Esqueci alguém? Abra uma issue ou um PR.
