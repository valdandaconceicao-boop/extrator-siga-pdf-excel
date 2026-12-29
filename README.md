# Extrator SIGA — PDF/TXT → Excel

Aplicação que extrai informações de relatórios em **PDF ou TXT**, compreende os campos e preenche tabela organizada para exportação em **Excel/CSV**, com execução **100% no navegador** — nenhum dado sai do computador.

> **Referência de portfólio.** Este repositório documenta a aplicação, o problema atendido e o funcionamento. Os exemplos utilizam somente dados fictícios. O executável não é publicado neste repositório.

## O problema

Relatórios em PDF são adequados para leitura, mas pouco eficientes para análise. Filtrar, somar, conferir duplicidades ou cruzar bases exigia cópia manual linha por linha para uma planilha, com tempo elevado e risco de erro de digitação.

## A solução

O fluxo de uso possui quatro etapas:

1. **Importe** — arraste o PDF ou TXT do relatório para a área indicada.
2. **Detecta** — o sistema reconhece o formato do relatório e lê os registros. Se o PDF for imagem (sem texto selecionável), ele tenta leitura por OCR local.
3. **Confere** — os dados aparecem em tabela para revisão, com auditoria de qualidade: duplicidades, divergências e registros incompletos são sinalizados antes da exportação.
4. **Exporta** — baixe o Excel estruturado, com abas de dados, dashboard de indicadores e aba de duplicidades, ou o CSV simples.

## O que ele faz

- Lê relatórios em **PDF e TXT** e extrai os registros automaticamente.
- Reconhece **vários formatos de relatório** do mesmo sistema.
- **OCR local** como reserva quando o PDF não tem texto selecionável.
- Tabela de conferência com busca, antes de exportar.
- **Situação do prazo** no relatório de documentos com data de previsão: coluna que classifica cada registro em vencido, próximo a vencer ou no prazo, com cor na prévia e no Excel e filtros rápidos (detalhes no histórico, V38).
- **Auditoria de qualidade**: duplicidade por etiqueta/selo e por número de série, divergências e itens sem cliente/local.
- Exportação em **Excel com várias abas** (dados extraídos, dashboard, duplicidades) e em **CSV**.
- Mensagens de erro em linguagem simples, dizendo o que fazer: dividir o PDF, reexportar em TXT, enviar o arquivo original etc.
- Processamento adaptativo para relatório grande não travar o navegador.

## Privacidade

O processamento ocorre **localmente, no navegador**. O arquivo não é enviado a servidor, não exige login e nenhuma cópia dos dados é armazenada.

## Tecnologias

- **HTML, CSS e JavaScript** em arquivo único (abre com dois cliques, sem instalar nada).
- **PDF.js** para ler o texto do PDF.
- **Tesseract.js (OCR)** embutido, para PDF que é imagem.
- **ExcelJS** para gerar o Excel com abas formatadas.

## Como usar

1. Abra o arquivo do sistema no navegador.
2. Arraste o relatório em PDF ou TXT para a área pontilhada.
3. Confira a tabela e os avisos de qualidade.
4. Clique em **Exportar Excel** (ou CSV) e baixe a planilha pronta.

## Autor

Valdan da Conceição de França — desenvolvedor.
Site: https://valdandaconceicao-boop.github.io/

## Histórico de versões

- **V40 (24/12/2026)** — armazém colado em letra no fim da descrição: quando a descrição termina em letra e o número do armazém vem grudado nela no PDF (ex. fictício: descrição "...COM H" + armazém 60 virando "...COM H60" no texto), o armazém agora é recuperado e a descrição volta ao original. A recuperação só acontece **com evidência**: o número final precisa ser igual ao armazém já lido em outras linhas do mesmo documento. Modelo legítimo terminado em número (ex.: "PRO5150", "DEP450") não é alterado, e sem evidência o sistema não inventa — o armazém fica vazio para conferência no original.
- **V39 (24/12/2026)** — limpeza da tela de prazo: removido o botão redundante de ordenação ("vencidos primeiro"), mantidos só os filtros rápidos (Todos / Só vencidos / Só próximos / Só no prazo); filtros corrigidos e provados clicando um a um.
- **V38 (24/12/2026)** — sistema de prazo, **só no relatório de documentos com data de previsão**: coluna nova "Situação do prazo" ao lado da data prevista — 🔴 vencido (previsão passou e o registro segue pendente), 🟡 próximo a vencer (hoje até 3 dias), 🟢 no prazo; registro concluído e registro sem data ficam neutros, sem inventar data. A cor aparece na prévia da tela **e** na planilha Excel exportada, com resumo de contadores no topo e filtros rápidos. A referência é a data do próprio relatório. A detecção é pelo **conteúdo/estrutura** do documento, nunca pelo nome do arquivo: relatório de outro formato — mesmo com título parecido — continua saindo como antes, sem coluna de prazo.
- **V37 (24/12/2026)** — correção do registro partido na virada de página: quando um registro começa no fim de uma página e continua no topo da seguinte, ele agora é remontado como um registro só, completo. O cabeçalho de cada página é ignorado sem fechar o registro aberto, e rótulos colados no valor (ex.: "Emissao02/01/2027", sem dois-pontos) são recuperados em vez de se perderem.
- **V36 (23/12/2026)** — correção na fronteira descrição × armazém: quando a descrição é longa e o número do armazém vem colado nela no PDF (ex.: descrição terminando em número), o armazém agora é recuperado em vez de vir vazio. Linhas normais não são alteradas.
- **V35** — versão anterior, base da documentação.
