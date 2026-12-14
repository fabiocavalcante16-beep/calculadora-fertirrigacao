# Calculadora de fertirrigação

Calculadora e simulador de fertirrigação para coqueiro e outras culturas. Calcula o volume de calda, a taxa e o tempo de injeção, a CE na linha (por dose ou por CE alvo), separa tanques A e B por compatibilidade, gera a ordem de serviço para imprimir e guarda o histórico com o acumulado de N, P₂O₅, K₂O e Ca.

## Referência

As contas seguem o livro:

> Vidal P., I. *Fertirrigación: desde la teoría a la práctica*. Universidad de Concepción, Chile, 2019.

| O que o app calcula | Onde está no livro |
|---|---|
| CE de cada adubo na linha | Cuadro 4.6, p. 79 |
| Volume mínimo de calda (200 kg de sais por 1.000 L e máximo de cada adubo) | p. 174 e Cuadro 4.2 |
| Compatibilidade e tanques A e B | p. 72 |
| Cloreto (acima de 140 mg/L) | p. 114 |
| Diluição usual de 1:200 a 1:500 | p. 174 |
| Lavagem e tempo de avanço | p. 175 e 176, Cuadro 9.2 |
| Limite de CE das culturas | Cuadro 5.5, p. 113 |

O coqueiro não está no livro. O limite de 2,8 dS/m é o valor do protótipo original e pode ser mudado no app.

É um cálculo de referência: confira antes de aplicar e meça a CE na saída do emissor.

## Como usar

**No computador, sem instalar nada:** baixe o arquivo `index.html` e abra no Chrome, Edge ou Firefox. Funciona sem internet.

**Como app no celular ou no computador:** abra o link do GitHub Pages deste repositório e use "Adicionar à tela inicial" (celular) ou "Instalar app" (computador). Depois da primeira abertura, funciona sem internet.

## Onde ficam os dados

Os setores e o histórico ficam guardados no navegador do aparelho. Outro aparelho não vê esses dados, e limpar os dados de navegação apaga tudo.

Para ter cópia de segurança, use "Baixar CSV" no Histórico e guarde o arquivo numa pasta (por exemplo, no Google Drive). "Importar CSV" traz os registros de volta sem duplicar os que já estão no aparelho.

## Arquivos

- `index.html`: o app inteiro, num arquivo só.
- `manifest.webmanifest`, `icone.svg` e `sw.js`: deixam o app instalável e disponível offline.
