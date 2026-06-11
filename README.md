# Acessibilidade Digital no E-commerce Brasileiro

Material empírico do estudo "Acessibilidade Digital no E-commerce: Uma Análise das Cinco Maiores Plataformas em Operação no Brasil", apresentado como trabalho da disciplina Trabalho Interdisciplinar: Pesquisa em Informática do curso de Sistemas de Informação da PUC Minas.

## Sobre

Este repositório reúne os dados brutos, planilhas de tabulação e protocolo de coleta utilizados na pesquisa, que avalia o nível de conformidade de cinco plataformas de e-commerce com as diretrizes do _Web Content Accessibility Guidelines_ (WCAG 2.1). O material é disponibilizado publicamente com a finalidade de favorecer a reprodutibilidade do estudo.

- **Plataformas analisadas:** Mercado Livre, Shopee, Amazon, Shein e Samsung.
- **Páginas auditadas por plataforma:** página inicial (home) e uma página de produto.
- **Ferramentas utilizadas:** Google Lighthouse, WAVE (WebAIM) e axe DevTools (Deque).
- **Data da coleta:** 9 de junho de 2026.
- **Total de auditorias:** 30 (5 plataformas × 2 páginas × 3 ferramentas).

## Autoria

- Henrique Luiz — 1493995@sga.pucminas.br
- Miguel Sanches — 1447044@sga.pucminas.br

Orientação: Ana Paula de Carvalho.

## Estrutura do repositório

```
.
├── README.md                   Este arquivo
├── LICENSE                     Licença de uso do material
├── protocolo/
│   └── protocolo_coleta.md     Protocolo de coleta adotado
├── coletas/
│   ├── 1_mercado_livre/
│   │   ├── home/               Relatórios das três ferramentas
│   │   └── produto/
│   ├── 2_shopee/
│   ├── 3_amazon/
│   ├── 4_shein/
└── └── 5_samsung/

```

## Arquivos por plataforma

Cada subpasta de plataforma contém duas pastas (`home` e `produto`), cada uma com três arquivos:

| Arquivo                            | Ferramenta        | Formato                                   |
| ---------------------------------- | ----------------- | ----------------------------------------- |
| `lighthouse_AAAA-MM-DD-HH-MM.html` | Google Lighthouse | Relatório HTML completo                   |
| `axe_AAAA-MM-DD-HH-MM.json`        | axe DevTools      | Relatório JSON (Full Report)              |
| `wave_AAAA-MM-DD-HH-MM.xlsx`       | WAVE              | Planilha com dados agregados e detalhados |

Os nomes dos arquivos seguem o padrão `[ferramenta]_AAAA-MM-DD-HH-MM`, em que a data e hora correspondem ao momento da auditoria.

## Como reproduzir

O protocolo completo de coleta está em `protocolo/protocolo_coleta.md` e descreve, entre outros pontos: o ambiente de execução (navegador, versão, resolução), o critério de seleção das plataformas, o critério de escolha da página de produto, o procedimento padrão antes de cada auditoria e a estrutura de registro dos dados.

Para reproduzir o estudo:

1. Leia o protocolo de coleta.
2. Configure o ambiente conforme a Seção 4 do protocolo.
3. Selecione as plataformas a partir do _Relatório Setores do E-commerce no Brasil_ da Conversion na edição mais recente.
4. Execute as auditorias conforme a Seção 7 do protocolo.

Ressalva sobre reprodutibilidade exata: as páginas auditadas são páginas dinâmicas, cujo conteúdo varia entre sessões em razão de mecanismos como personalização, A/B testing e carregamento sob demanda. Em consequência, auditorias subsequentes apresentarão variações nos números absolutos reportados. Os dados deste repositório correspondem ao estado das páginas no momento específico da coleta.

## Limitações conhecidas

- As ferramentas automatizadas utilizadas cobrem apenas parte dos critérios de sucesso do WCAG 2.1. Critérios do princípio da compreensibilidade, em particular, dependem predominantemente de avaliação humana e não são plenamente verificáveis de forma automatizada.
- O recorte de duas páginas por plataforma é uma amostragem do fluxo de compra, não uma cobertura exaustiva da plataforma.

## Licença

O material deste repositório é disponibilizado sob a licença **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Você pode copiar, redistribuir, adaptar e utilizar o material para qualquer finalidade, inclusive comercial, desde que atribua o devido crédito aos autores originais. O texto completo da licença está em `LICENSE`.
