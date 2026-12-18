# Bíblia Figueiredo, edição Toma e Lê

A Bíblia católica completa em português, com os 73 livros, sob **licença aberta** ([CC BY 4.0](LICENSE)). Você pode usar o texto em apps, sites, material de catequese, livros e pesquisa, inclusive com fins comerciais. A única condição é citar a fonte.

É o texto que o app [Toma e Lê](https://tomaele.com.br) usa para ler a Bíblia inteira em um ano.

| | |
|---|---|
| Tradução | Pe. António Pereira de Figueiredo (1725-1797), feita a partir da Vulgata latina |
| Livros | 73 (cânon católico), na ordem e na numeração da Vulgata |
| Versículos | 35.811 em 1.334 capítulos |
| Ortografia | atualizada para a regra atual do português do Brasil |
| Versão | 0.9.0 (ver [CHANGELOG](CHANGELOG.md)) |

## Como citar

Use este crédito em qualquer lugar onde o texto aparecer (rodapé do site, tela "Sobre" do app, página de créditos do livro):

> Bíblia Figueiredo, edição Toma e Lê (tomaele.com.br). Licença CC BY 4.0.

Se houver espaço, prefira a forma longa:

> Bíblia Figueiredo, edição Toma e Lê (tomaele.com.br). Tradução do Pe. António Pereira de Figueiredo, estabelecida pelo Toma e Lê a partir das edições de 1782, 1828, 1885 e 1950. Licença CC BY 4.0.

Na web, faça "tomaele.com.br" virar um link. Se você mudar o texto, diga isso no crédito (por exemplo: "texto adaptado").

## Formatos

Todos os arquivos têm o mesmo texto e são gerados juntos a cada versão.

| Arquivo | Para quê |
|---|---|
| [`json/livros.json`](json/livros.json) | Lista dos livros: código USFM, código OSIS, nome, nº de capítulos e de versículos por capítulo |
| `json/<LIVRO>.json` | Um livro por arquivo (`json/GEN.json`, `json/PSA.json`…) |
| `json/biblia.json` | A Bíblia inteira num arquivo só |
| `figueiredo.sqlite` | Banco SQLite com as tabelas `livros` e `versiculos` e o índice de busca `busca` (FTS5, ignora acentos) |
| `figueiredo.csv` | Uma linha por versículo, para planilhas e análise de dados |
| `usfm/` | USFM 3.0, um arquivo por livro: o formato do Paratext e da maioria das ferramentas de Bíblia |
| `osis/figueiredo.osis.xml` | OSIS 2.1.1: o formato usado para gerar módulos SWORD (And Bible, Xiphos) |
| `pendentes.csv` | Os versículos ainda em conferência (ver abaixo) |
| `metadados.json` | Versão, data, contagens e o sha256 de cada arquivo |

Formato de um livro em JSON:

```json
{
  "livro": "GEN",
  "osis": "Gen",
  "nome": "Gênesis",
  "capitulos": [
    {"cap": 1, "versiculos": [
      {"v": 1, "texto": "No princípio criou Deus o céu e a terra.", "conferido": true}
    ]}
  ]
}
```

Busca no SQLite:

```sql
SELECT livro, cap, v, texto FROM busca WHERE busca MATCH '"no principio"';
```

## Numeração

A numeração é a da **Vulgata**, a mesma da tradução de Figueiredo. Ela difere da numeração das Bíblias protestantes e de algumas católicas recentes. Os casos mais comuns:

- **Salmos:** na maior parte dos salmos, o número da Vulgata é um a menos que o do hebraico. O "Salmo 91" (hebraico) é o **Salmo 90** aqui, e o "Salmo 23" é o **Salmo 22**. O Salmo 9 da Vulgata junta os salmos 9 e 10 do hebraico, e o 147 da Vulgata corresponde ao final do 147 hebraico.
- **Ester:** os trechos gregos estão nos capítulos 10,4 a 16, depois do texto hebraico, como na Vulgata.
- **Daniel:** o Cântico dos três jovens fica em Daniel 3; Susana e Bel e o Dragão são os capítulos 13 e 14.
- **Joel e Malaquias:** a divisão de capítulos e versículos segue a Vulgata e não as edições modernas.

Os nomes dos livros seguem o uso atual no Brasil (1 e 2 Samuel, 1 e 2 Reis, 1 e 2 Crônicas), e não os da Vulgata (1 a 4 Reis, 1 e 2 Paralipômenos). Os códigos dos livros são os do padrão USFM; o JSON e o SQLite trazem também o código OSIS.

## Como o texto foi estabelecido

Não havia uma Figueiredo digital confiável. As transcrições existentes vinham de OCR, com versículos vazios, notas de rodapé coladas ao texto e palavras estragadas. Esta edição foi montada assim:

1. **Base:** a edição de 1950 (Editora das Américas, São Paulo, 12 volumes de texto), escaneada pelo Internet Archive.
2. **Leitura:** quatro OCRs diferentes da mesma página foram comparados palavra a palavra. Uma palavra só foi aceita quando leituras independentes concordaram.
3. **Desempate:** as edições de 1782-1790 e 1801 (a 1ª edição, Lisboa), 1828 (Londres) e 1885 (Lisboa), todas em domínio público. A Vulgata Clementina serviu de medida para achar versículos cortados ou com nota colada.
4. **Volta a Figueiredo:** a edição de 1950 foi "adaptada à ortografia oficial e revista". Em várias centenas de pontos, a revisão de 1950 trocou palavras de Figueiredo por outras. Onde as edições antigas concordam entre si, o texto voltou à palavra de Figueiredo. As notas e os comentários da edição de 1950 não entram aqui.
5. **Ortografia:** atualizada pelas regras de 1971 e 1990 ("sôbre" → "sobre", "idéia" → "ideia"). As formas clássicas que ainda são português correto, como mesóclises e contrações ("lho", "no-lo"), foram mantidas.
6. **Conferência na imagem:** o texto inteiro foi lido versículo a versículo contra a página do scan. Mais de 6 mil versículos foram corrigidos nessa etapa.

### Palavras trocadas pela edição

Para não ofender nem confundir o leitor de hoje, a edição troca estas palavras em todas as ocorrências:

| Figueiredo | Esta edição |
|---|---|
| corno | chifre |
| alimária | animal |
| polilha | traça |
| embigo | umbigo |
| abendiçoar | abençoar |
| frauta | flauta |
| frecha | flecha |
| rinocerote | rinoceronte |
| nojo (no sentido de luto) | luto |

Fora essas trocas, o texto é o de Figueiredo.

## Conferência

Cada versículo tem o campo `conferido`:

- `true` (34.481 versículos, 96,3%): o texto foi confirmado pelas leituras independentes e pelas edições antigas, ou corrigido contra a imagem do scan.
- `false` (1.330 versículos, 3,7%): **em conferência**. É o melhor texto que temos, mas ainda falta a confirmação final. A lista está em [`pendentes.csv`](pendentes.csv). A maioria está em Salmos, Ezequiel, Isaías e Eclesiástico.

A versão 1.0 sai quando todos os versículos estiverem conferidos.

## Achou um erro?

- No app Toma e Lê: toque e segure o versículo e escolha "Reportar erro".
- Aqui: abra uma *issue* com a referência (ex.: Gn 1,1), o texto como está e o texto como deveria ser. Se puder, diga em que edição você conferiu.
- Por e-mail: erros@tomaele.com.br.

As correções entram na versão seguinte, com registro no [CHANGELOG](CHANGELOG.md).

## Direitos

- **A tradução** de Figueiredo (séc. XVIII) está em domínio público. As edições de 1782, 1801, 1828 e 1885 também estão.
- **Esta edição** (o texto estabelecido, a ortografia atualizada, as correções e a organização dos dados) é distribuída pelo Toma e Lê sob a licença [Creative Commons Atribuição 4.0 Internacional](https://creativecommons.org/licenses/by/4.0/deed.pt-br). O texto completo da licença está em [LICENSE](LICENSE).
- **Não fazem parte desta edição:** as notas, os comentários e as introduções da edição de 1950, nem qualquer outra tradução.

Esta é uma edição independente. A edição de 1950 tinha *Nihil obstat* e *Imprimatur*, mas eles não se estendem a esta edição digital, que ainda não tem aprovação eclesiástica própria.
