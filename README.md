<h1 align="center">💔 I HATE PDF</h1>

<p align="center"><b>Menos megabytes. Mesma raiva.</b><br>
Canivete suíço de PDF auto-hospedado: 23 ferramentas num só container, sem cadastro, sem nuvem de terceiros e sem limite de uso.</p>

<p align="center"><img src="docs/screenshots/compress.jpg" alt="Tela de compressão" width="900"></p>

---

## Por que existe

O portal aceita 5 MB e o seu PDF tem 48. O contrato precisa de uma assinatura. A planilha virou PDF e alguém quer ela de volta. Os sites "grátis" pedem cadastro, limitam o uso diário e, pior, **ficam com uma cópia do seu documento**.

O I HATE PDF roda **na sua máquina ou no seu servidor**. O arquivo entra, é processado e some: uploads e arquivos temporários são apagados mesmo quando dá erro, e as saídas expiram em 10 minutos. Serve para uso pessoal, para o escritório inteiro na rede local ou publicado atrás de um proxy.

## O arsenal

| Grupo | Ferramentas |
|---|---|
| 🗜️ **Esmagar** | **Comprimir** em 4 perfis (até o *Modo Xerox*, preto e branco puro), tons de cinza e **tamanho máximo em MB**: ele busca o nível mais leve que cabe. Se o resultado ficar maior que o original, devolve o original otimizado. |
| 🔁 **Converter** | Word ⇄ PDF (parágrafos de verdade, não caixas de texto), Imagens ⇄ PDF, PDF → Texto (sem cabeçalho e rodapé, com OCR para digitalizados), PDF → Excel (tabelas com e sem grade) |
| 📑 **Organizar** | Juntar (sem estragar as fontes de boletos), Esquartejar, Reorganizar e excluir páginas, Girar, Várias por folha, Remover páginas em branco |
| 🔒 **Segurança** | Trancar com senha (AES-256), Tirar senha, **Tarja Preta** (CPF, CNPJ, e-mail, telefone e termos livres; remove o texto de verdade, não só cobre), **Exorcizar** (tira JavaScript, anexos, metadados e links), Metadados |
| ✏️ **Editar** | **Editor visual** estilo Word *(em teste)*: reescreve texto existente, adiciona texto, assinatura, imagens, carimbos, marca-texto e corretivo, e preenche formulários. Também tem Marca d'água, Numerar páginas, **PDF pesquisável** (OCR invisível), Achatar e Extrair imagens. |
| 🔤 **Fontes** | 44 fontes livres servidas pelo próprio app: equivalentes métricas do Office (Arial, Times, Calibri, Cambria...) e populares do Google Fonts, com prévia e download |

Cada ferramenta tem link direto (`http://host:666/#redact`, `#merge`, `#editor`...), bom para favoritar ou mandar para o colega.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/editor.jpg" alt="Editor de PDF"></td>
<td width="50%"><img src="docs/screenshots/fonts.jpg" alt="Biblioteca de fontes"></td>
</tr>
</table>

## Subindo

```bash
git clone https://github.com/pharaujojr/ihatepdf.git
cd ihatepdf
docker compose up -d --build
```

Acesse **http://localhost:666**. O primeiro build demora alguns minutos por causa do LibreOffice e do Tesseract.

| Variável | Padrão | O que faz |
|---|---|---|
| `MAX_JOBS` | 2 | Processos pesados simultâneos (compressão, OCR, conversões) |
| `MAX_QUEUE` | 20 | Tamanho máximo da fila antes de recusar |

O `docker-compose.yml` limita o container a 2 CPUs e 3 GB de RAM. Ajuste para o seu hardware.

### Sem Docker

Requer Node.js 22+, Ghostscript, poppler-utils, ImageMagick, LibreOffice, Tesseract (com `por`) e `pip install pdf2docx pikepdf openpyxl langdetect`.

```bash
npm install
npm start
```

## Segurança

- O container roda como usuário sem privilégios (`node`).
- O LibreOffice usa um perfil endurecido: sem macros e sem links ou imagens externas, o que evita SSRF.
- O ImageMagick fica restrito aos formatos usados, com limites de recurso (`tools/imagemagick-policy.xml`).
- Nomes de arquivo nunca viram HTML, e as respostas levam cabeçalhos CSP, `nosniff` e frame-deny.
- **Não há autenticação.** Para publicar na internet, coloque atrás de um proxy com login (Cloudflare Access, Authelia, basic auth...).

## Os perfis de compressão

Todos usam Ghostscript com recompressão forçada dos JPEGs, seguida de otimização sem perdas (pikepdf):

| Perfil | Resolução | Para quê |
|---|---|---|
| Apertar um Cadinho | 150 dpi | Boa qualidade, redução moderada |
| Compressão Marromeno | 72 dpi | O equilíbrio |
| Compressão Braba das Braba | 40 dpi | JPEG agressivo, para quando só o tamanho importa |
| Modo Xerox | 1 bit (CCITT G4) | Digitalizados: o texto vira preto puro e o arquivo, quase nada |

## Licença

O código deste repositório está sob a **[licença MIT](LICENSE)**.

> ⚠️ **Atenção a duas dependências AGPL-3.0:** o [PyMuPDF](https://github.com/pymupdf/PyMuPDF), importado pelos scripts em `tools/`, e o [Ghostscript](https://www.ghostscript.com/), executado como programa à parte. Elas **não** ficam sob MIT. Quem redistribuir o app, ou oferecê-lo como serviço a terceiros, precisa cumprir a AGPL dessas partes. Na prática, isso significa disponibilizar o código-fonte, inclusive das suas modificações, a quem usar o serviço. Para uso próprio ou interno, nada muda. Se precisar de outra coisa, a Artifex vende licenças comerciais de ambos.

As fontes em `public/fonts/web/` seguem as licenças originais (OFL, Apache e UFL), com os textos em [`public/fonts/licenses/`](public/fonts/licenses/).

O nome é uma brincadeira: o projeto **não tem relação** com o iLovePDF nem com qualquer outro serviço.

## Créditos

Este app é a cola entre ferramentas que outras pessoas passaram anos construindo. A lista completa, com links e licenças, está em **[CREDITS.md](CREDITS.md)**. Em destaque: [Ghostscript](https://www.ghostscript.com/), [PyMuPDF](https://github.com/pymupdf/PyMuPDF), [pdf2docx](https://github.com/ArtifexSoftware/pdf2docx), [pikepdf](https://github.com/pikepdf/pikepdf), [LibreOffice](https://www.libreoffice.org/), [Tesseract](https://github.com/tesseract-ocr/tesseract), [Poppler](https://poppler.freedesktop.org/), [ImageMagick](https://imagemagick.org/) e o [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF), que inspirou boa parte das ferramentas avulsas.
