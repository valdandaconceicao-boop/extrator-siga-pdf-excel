# Como funciona, por dentro

Explicação simples do caminho que o dado faz dentro do sistema. Todos os exemplos são fictícios.

## 1. Leitura do arquivo

- **PDF com texto:** a biblioteca PDF.js lê o texto página por página, direto no navegador.
- **PDF imagem:** se não houver texto selecionável suficiente, o sistema tenta OCR local com Tesseract.js.
- **TXT:** o texto é lido como está, que é o caminho mais rápido e confiável.

## 2. Reconhecimento do formato

Cada formato de relatório tem uma estrutura própria (cabeçalho, colunas, ordem dos campos). O sistema procura as marcas de cada formato conhecido e escolhe o leitor certo. Se nada casar, ele avisa em linguagem simples em vez de entregar planilha vazia.

## 3. Montagem dos registros

As linhas do relatório viram registros com campos nomeados: ordem de serviço, equipamento, etiqueta, número de série, cliente/local, status, datas e atendente, conforme o formato. Exemplo fictício:

| OS | Equipamento | Etiqueta | Cliente | Status |
| --- | --- | --- | --- | --- |
| 1001 | Rádio HT Exemplo | EX-001 | Empresa Exemplo | Recebido |
| 1002 | Rádio HT Exemplo | EX-002 | Empresa Exemplo | Em análise |

## 4. Conferência e qualidade

Antes de exportar, o sistema audita a base extraída:

- etiqueta/selo repetido;
- número de série repetido;
- divergência entre registros parecidos;
- registro sem cliente/local.

O que precisa de ciência aparece sinalizado. Nada é apagado escondido: a tabela continua disponível para conferência.

## 5. Situação do prazo (relatório de documentos)

Um dos formatos — o relatório de documentos com data de previsão e status — ganha uma leitura de prazo automática:

- o sistema reconhece esse formato pela **estrutura do conteúdo** (blocos de documento com cliente, data de previsão e status), nunca pelo nome do arquivo;
- cada registro é classificado contra a data de referência do próprio relatório: **vencido** (previsão passou e segue pendente), **próximo a vencer** (hoje até 3 dias) ou **no prazo**; concluído e sem data ficam neutros;
- a classificação vira coluna na tabela, com cor (vermelho, amarelo, verde), resumo de contadores e filtros rápidos;
- nos outros formatos, nada disso aparece: a saída continua a mesma de sempre.

Exemplo fictício: documento 2001, previsão 10/01/2027, status pendente, relatório de 12/01/2027 → "Vencido há 2 dias".

## 6. Exportação

- **Excel:** arquivo com abas — dados extraídos, dashboard de indicadores e duplicidades — gerado com ExcelJS.
- **CSV:** arquivo simples, para importar em outro sistema.

## Limites honestos

- PDF protegido por senha não é lido: o sistema avisa e pede a cópia sem senha ou o TXT.
- PDF muito grande pode precisar ser dividido em partes.
- OCR ajuda, mas texto selecionável sempre lê melhor. Quando der, prefira TXT.
