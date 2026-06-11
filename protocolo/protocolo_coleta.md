# Protocolo de Coleta de Dados

**Trabalho:** Acessibilidade Digital no E-commerce — Uma análise das cinco maiores plataformas em operação no Brasil
**Data de elaboração:** 08/06/2026
**Responsáveis:** Henrique Luiz Fontes da Silva e Miguel Sanches Braga Inácio
**Versão:** 1.0

---

## 1. Objetivo do protocolo

Este documento define as condições, instrumentos e procedimentos a serem seguidos na fase de coleta de dados do trabalho. Sua finalidade é garantir que todas as auditorias sejam realizadas sob condições padronizadas, de modo que os resultados obtidos para as diferentes plataformas sejam comparáveis entre si e reproduzíveis por terceiros.

Uma vez iniciada a coleta definitiva (após o piloto), este protocolo não deve ser alterado. Qualquer alteração exigirá nova execução das auditorias já realizadas, para preservar a comparabilidade.

---

## 2. Corpus de análise

A coleta incidirá sobre as cinco plataformas de e-commerce com maior tráfego em operação no Brasil, conforme o Relatório Setores do E-commerce no Brasil publicado pela Conversion, edição de janeiro/2026, consultada em 07/05/2026.

| #   | Plataforma    | URL base                         |
| --- | ------------- | -------------------------------- |
| 1   | Mercado Livre | https://www.mercadolivre.com.br/ |
| 2   | Shopee        | https://shopee.com.br/           |
| 3   | Amazon        | https://www.amazon.com.br/       |
| 4   | Shein         | https://br.shein.com/            |
| 5   | Samsung       | https://www.samsung.com/br/      |

**Critério de inclusão:** as cinco primeiras posições do ranking de tráfego do relatório de referência.

---

## 3. Páginas auditadas

Para cada plataforma, serão auditadas duas páginas:

**3.1 Página inicial (home)**

Endereço raiz da plataforma, acessado a partir da URL base sem parâmetros adicionais.

**3.2 Página de produto**

Critério de seleção adotado: Primeiro produto destacado na home, contado da esquerda para a direita, de cima para baixo

O mesmo critério deve ser aplicado às cinco plataformas, sem exceção.

---

## 4. Ambiente de execução

Todas as auditorias devem ser executadas sob as seguintes condições:

| Parâmetro              | Valor adotado                           |
| ---------------------- | --------------------------------------- |
| Sistema operacional    | Windows 10                              |
| Navegador              | Google Chrome                           |
| Versão do navegador    | 149.0.7827.53 64 bits                   |
| Modo de navegação      | Janela anônima (Ctrl+Shift+N)           |
| Extensões ativas       | Apenas as três ferramentas de auditoria |
| Resolução de tela      | 1920 × 1080                             |
| Modo de auditoria      | Desktop                                 |
| Estado de autenticação | Não Logado                              |
| Geolocalização         | Brasil                                  |

**Procedimento padrão antes de cada auditoria:**

1. Abrir janela anônima do Chrome.
2. Acessar a URL exata da página a ser auditada.
3. Aguardar o carregamento completo da página (sem interagir, rolar ou clicar).
4. Executar a ferramenta de auditoria.
5. Aguardar a conclusão da análise.
6. Exportar / capturar o resultado conforme a Seção 6.

---

## 5. Ferramentas de auditoria

### 5.1 Google Lighthouse

- **Localização:** DevTools do Chrome → aba Lighthouse.
- **Configuração:** marcar apenas "Accessibility" como categoria. Modo "Navigation". Device: "Desktop".
- **Dado principal a coletar:** pontuação de acessibilidade (0–100).
- **Dados complementares:** lista de auditorias falhadas, com nome do check e critério WCAG associado.

### 5.2 WAVE (WebAIM)

- **Localização:** extensão WAVE Evaluation Tool para Chrome.
- **Dados a coletar:**
  - Número de Errors
  - Número de Contrast Errors
  - Número de Alerts
  - Número de Features
  - Número de Structural Elements
  - Número de ARIA

### 5.3 axe DevTools (Deque)

- **Localização:** DevTools do Chrome → aba axe DevTools.
- **Modo:** Full Page Scan.
- **Dados a coletar:**
  - Número total de violações
  - Para cada violação: regra violada, impacto (minor / moderate / serious / critical), critério WCAG associado, número de elementos afetados.
  - Os relatórios são exportados no formato Full Report JSON, disponível mediante autenticação prévia na extensão.

---

## 6. Registro e armazenamento

### 6.1 Estrutura de pastas

```
coleta/
├── protocolo.md (este documento)
├── planilha_coleta.xlsx
├── posicao_nome_plataforma_1/
│   ├── home/
│   │   ├── lighthouse_YYYY-MM-DD.html
│   │   ├── lighthouse_YYYY-MM-DD.png
│   │   ├── wave_YYYY-MM-DD.png
│   │   └── axe_YYYY-MM-DD.json
│   └── produto/
│       ├── lighthouse_YYYY-MM-DD.html
│       ├── lighthouse_YYYY-MM-DD.png
│       ├── wave_YYYY-MM-DD.png
│       └── axe_YYYY-MM-DD.json
├── posicao_nome_plataforma_2/
│   └── ...
└── ...
```

### 6.2 Convenção de nomenclatura

Todos os arquivos seguem o padrão: `[ferramenta]_[data].extensão`, com data no formato `YYYY-MM-DD`.

### 6.3 Backup

A pasta de coleta deve ser sincronizada em Google Drive (ou repositório equivalente) ao final de cada sessão de trabalho.

### 6.4 Planilha de coleta

A planilha `planilha_coleta.xlsx` contém três abas:

**Aba "Configuração"** — registro do ambiente de execução (Seção 4 deste protocolo).

**Aba "Auditorias"** — uma linha por auditoria (30 linhas no total). Colunas:

| Plataforma | Página (home/produto) | URL | Data/Hora | Ferramenta | Pontuação | Nº violações | Nº alertas | Arquivo de evidência |

**Aba "Violações detalhadas"** — uma linha por violação individual identificada. Colunas:

| Plataforma | Página | Ferramenta | Regra/Check | Severidade | Critério WCAG | Princípio (P/O/C/R) | Nº elementos afetados |

---

## 7. Procedimento de execução

A coleta seguirá duas fases:

### 7.1 Fase piloto

Selecionar uma das cinco plataformas e executar o protocolo completo (duas páginas × três ferramentas = seis auditorias). Objetivo: identificar problemas no protocolo antes da coleta definitiva.

Após o piloto, revisar:

- Algum campo da planilha faltou?
- Houve ambiguidade na escolha da página de produto?
- Todas as exportações funcionaram?
- O tempo estimado por auditoria está realista?

Ajustar o protocolo e a planilha conforme necessário. **Dados do piloto serão descartados** se houver alteração no protocolo; mantidos se nada mudar.

### 7.2 Coleta definitiva

Auditar as plataformas restantes em sequência, idealmente no menor intervalo de tempo possível (poucos dias), para minimizar o risco de alterações de layout das plataformas durante a coleta.

A cada auditoria concluída, marcar na tabela de controle abaixo.

---

## 8. Controle de progresso

| Plataforma | Home — Lighthouse | Home — WAVE | Home — axe | Produto — Lighthouse | Produto — WAVE | Produto — axe |
| ---------- | :---------------: | :---------: | :--------: | :------------------: | :------------: | :-----------: |
| 1          |         ☐         |      ☐      |     ☐      |          ☐           |       ☐        |       ☐       |
| 2          |         ☐         |      ☐      |     ☐      |          ☐           |       ☐        |       ☐       |
| 3          |         ☐         |      ☐      |     ☐      |          ☐           |       ☐        |       ☐       |
| 4          |         ☐         |      ☐      |     ☐      |          ☐           |       ☐        |       ☐       |
| 5          |         ☐         |      ☐      |     ☐      |          ☐           |       ☐        |       ☐       |

---

## 9. Conferência final

Antes de encerrar a coleta, realizar verificação por amostragem:

- Selecionar aleatoriamente cinco violações da aba "Violações detalhadas".
- Para cada uma, voltar ao arquivo de evidência original (relatório exportado ou print).
- Confirmar que a violação foi registrada corretamente quanto a: regra, severidade, critério WCAG e princípio.
- Caso seja identificado erro sistemático de classificação, revisar todas as entradas afetadas.

Registrar abaixo a conclusão da conferência:

- [ ] Conferência realizada em **\_** / **\_** / **\_**
- [ ] Responsável pela conferência: **\*\*\*\***\_\_\_\_**\*\*\*\***
- [ ] Inconsistências encontradas: **\*\*\*\***\_\_\_\_**\*\*\*\***
- [ ] Ações corretivas adotadas: **\*\*\*\***\_\_\_\_**\*\*\*\***

---

## 10. Observações livres

- Geralmente, as plataformas não incluem textos alternativos para imagens de avaliações de usuários, na página de um produto.

---
