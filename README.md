# 📦 PCM · Prioridade de Itens & Catálogo

> Planilha legada de solicitações de compra → ranking de demanda + estoque + fotos padronizadas → ZIP pronto para catálogo.
> **Um único arquivo HTML. Offline. Sem backend, sem banco, sem framework.**

## O problema

- Planilha legada com **100 mil+ linhas** de solicitações de compra acumuladas por anos;
- Priorizar itens por recorrência de pedidos exigia contagem e conferência manual;
- Saldo de estoque consultado **item a item** no ERP;
- Catálogo de **4.400+ itens** precisava de foto padronizada (3:4) por item;
- Ambiente corporativo gerenciado: **Python bloqueado**, sem permissão para instalar nada.

## A solução

Uma ferramenta *single-file* que roda no navegador com duplo clique:

| Módulo | O que faz |
|---|---|
| **Ranking** | Lê `.xlsx/.xls` (multi-abas), conta pedidos por código, calcula mediana/total de quantidade, 1ª e última solicitação, SCs distintas. Ordena por recorrência com desempate determinístico. |
| **Qualidade de dados** | Relatório de excluídas e avisos com linha original do Excel; normalização de datas (serial, `dd/mm/aa`, ISO), quantidades pt-BR, zeros à esquerda e notação científica. |
| **Filtros** | Período livre + presets (ano, 12 meses, 90 dias), busca por código/descrição e fila **"só incompletos"** (sem foto ou sem estoque). |
| **Estoque** | Importa export do ERP (CSV/XLSX) com join por código e soma multi-armazém — ou edição manual inline por item. Manual tem precedência e fica auditado (`estoque_fonte`). |
| **Fotos** | Importação em lote (nome do arquivo = código), importação de pasta, associação manual por clique. Correção de EXIF, corte/ajuste para **3:4**, saída JPG com fundo branco. |
| **Exportação** | ZIP único: JSON + CSV na raiz, `img/` com as fotos nomeadas pelo código, relatório de problemas quando houver. |
| **Continuidade** | Importa o próprio ZIP exportado e restaura estoques, filtro e fotos — trabalho de vários dias sem perder progresso. |

## Princípios de arquitetura

- **Restrição vira requisito:** sem Python no ambiente → o navegador é o runtime.
- **Sem overengineering:** 100k linhas cabem folgado na RAM; agregação é um `Map`. SQLite, ORM ou bundler só adicionariam peso e pontos de falha.
- **Dependência mínima:** apenas [SheetJS](https://sheetjs.com) para ler Excel. O **escritor e o leitor de ZIP são próprios** (~100 linhas, método *store* + CRC32; leitura de *deflate* via `DecompressionStream` quando disponível).
- **Privacidade por arquitetura:** 100% client-side. Nenhum dado sai da máquina — não existe servidor para onde sair.

## Como usar

1. Baixe `index.html` e abra no navegador (Chrome/Edge).
2. Carregue a planilha de solicitações (`.xlsx/.xlsm/.xls`).
3. Filtre o período, busque itens, marque "só incompletos" para ver a fila de trabalho.
4. Estoque: importe o export do ERP **ou** clique na célula da coluna Estoque e digite.
5. Fotos: arraste imagens nomeadas pelo código (ex.: `00000000123.jpg`) ou associe manualmente clicando na célula 📷.
6. **📦 Exportar catálogo ZIP** — este é o seu "salvar".
7. No dia seguinte: importe o ZIP, carregue a planilha e continue de onde parou.

### Layout esperado da planilha

| Coluna | Conteúdo |
|---|---|
| D | Data da solicitação |
| E | Nº da solicitação de compra (SC) |
| F | Código do item no armazém |
| G | Descrição do item |
| H | Quantidade solicitada |

Dados a partir da **linha 5**. Layout configurável no início do script (`COL` e `FIRST_ROW`).

### Estrutura do ZIP exportado

```
catalogo_prioridade_itens_<de>_a_<ate>.zip
├── prioridade_itens_<de>_a_<ate>.json
├── prioridade_itens_<de>_a_<ate>.csv
├── problemas_....csv        ← apenas se houver excluídas/avisos
└── img/
    ├── 00000000123.jpg
    └── ...
```

Exemplo de item no JSON (dados fictícios):

```json
{
  "prioridade": 1,
  "codigo": "00000000123",
  "descricao": "ROLAMENTO 6204 ZZ (exemplo)",
  "pedidos": 25,
  "scs_distintas": 22,
  "quantidade_mediana": 15,
  "quantidade_total": 412,
  "estoque_atual": 8,
  "estoque_fonte": "manual",
  "imagem": "img/00000000123.jpg",
  "data_primeira_solicitacao": "2025-01-14",
  "data_ultima_solicitacao": "2026-05-03"
}
```

## Regras de negócio

- **Pedidos** = nº de ocorrências do código na planilha (cada linha = uma solicitação do item);
- Quantidade inválida/≤ 0 **não derruba o pedido** — vira aviso e fica fora da mediana;
- Desempate do ranking: pedidos ↓ → mediana ↓ → última solicitação ↓ → código ↑;
- Códigos numéricos com menos de 11 dígitos recebem zeros à esquerda (opcional);
- Ano com 2 dígitos: `< 50` → 20xx, senão 19xx;
- Estoque manual **vence** o importado; campo vazio limpa o manual;
- Verificação de sanidade: Σ pedidos = linhas válidas no período.

## Padrão de imagem

| Parâmetro | Valor |
|---|---|
| Proporção | 3:4 (retrato) |
| Resolução | 900×1200 px (padrão) · 600×800 · 1200×1600 |
| Formato | JPG, qualidade 85%, fundo branco |
| Enquadramento | *Cortar* (center-crop) ou *Ajustar* (sem corte, ideal para peças técnicas) |
| Nome | `CODIGO.jpg` |

## Limitações conhecidas

- Estado vive **em memória**: recarregar a página perde o que não foi exportado. O ZIP é a persistência.
- Fotos restauradas do ZIP não são reprocessadas ao mudar resolução (já estão padronizadas).
- HEIC (iPhone) não decodifica no navegador — converta para JPG antes.
- ZIP sem Zip64: até ~4 GB / 65k arquivos (suficiente para o caso de uso).
- SheetJS via CDN por padrão; para offline total, veja abaixo.

## 100% offline

Baixe [`xlsx.full.min.js`](https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js) e cole o conteúdo dentro de um `<script>` no lugar da tag com `src` (mantenha o cabeçalho de licença — Apache-2.0). O arquivo final (~1 MB) roda sem rede e cabe num e-mail.

## Privacidade e dados

Este repositório contém **apenas a ferramenta**. Nenhum dado real de empresa, itens, estoques ou imagens é versionado. Screenshots usam dados fictícios. Todo o processamento acontece no navegador do usuário.

## Roadmap (se um dia fizer sentido)

- Integração REST com ERP (depende de liberação da TI — o caminho atual é o export);
- Export direto para modelo Power BI;
- Geração de etiquetas/QR code por item.

## Licença

MIT © Enzo Marujo
