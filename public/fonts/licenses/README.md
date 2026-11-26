# Licenças das fontes

As fontes em `../web/` vêm do [Google Fonts](https://github.com/google/fonts) e são redistribuídas
conforme as licenças originais, cujos textos estão nesta pasta (um arquivo por família):

- `*-OFL.txt`: SIL Open Font License 1.1
- `*-LICENSE.txt`: Apache License 2.0 (Homemade Apple, Permanent Marker, Satisfy)
- `*-UFL.txt`: Ubuntu Font Licence 1.0 (Ubuntu)

As fontes "padrão" (Liberation, Carlito, Caladea, DejaVu) não ficam no repositório: são
copiadas dos pacotes do Debian na hora do build da imagem e mantêm as licenças desses pacotes
(OFL 1.1 para Liberation e Carlito, Apache 2.0 para Caladea, licença Bitstream Vera/DejaVu para DejaVu).

As licenças valem para as fontes, não para o código do app (MIT, ver `LICENSE` na raiz).
