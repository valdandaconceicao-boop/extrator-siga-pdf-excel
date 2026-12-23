# Extrator SIGA — PDF/TXT → Excel

Sistema que eu criei para transformar relatório em **PDF ou TXT** em planilha **Excel/CSV organizada**, rodando **100% no navegador** — nenhum dado sai do computador de quem usa.

> **Referência de portfólio.** Este repositório documenta o sistema, o problema que ele resolve e como ele funciona. Os exemplos aqui usam somente dados fictícios. O arquivo executável é um HTML único de uso interno e não é publicado aqui sem uma versão limpa, sem marcação interna.

## O problema

Relatório de sistema costuma sair em PDF: bonito para ler, péssimo para trabalhar. Para filtrar, somar, conferir duplicidade ou cruzar com outra base, alguém tinha que copiar linha por linha para uma planilha — horas de trabalho manual e erro de digitação no caminho.

## A solução

Você arrasta o relatório para a página e o sistema faz o resto, em quatro passos:

1. **Importe** — arraste o PDF ou TXT do relatório para a área indicada.
2. **Detecta** — o sistema reconhece o formato do relatório e lê os registros. Se o PDF for imagem (sem texto selecionável), ele tenta leitura por OCR local.
3. **Confere** — os dados aparecem em tabela para revisão, com auditoria de qualidade: duplicidades, divergências e registros incompletos são sinalizados antes da exportação.
4. **Exporta** — baixe o Excel estruturado, com abas de dados, dashboard de indicadores e aba de duplicidades, ou o CSV simples.

## O que ele faz

- Lê relatórios em **PDF e TXT** e extrai os registros automaticamente.
- Reconhece **vários formatos de relatório** do mesmo sistema.
- **OCR local** como reserva quando o PDF não tem texto selecionável.
- Tabela de conferência com busca, antes de exportar.
- **Auditoria de qualidade**: duplicidade por etiqueta/selo e por número de série, divergências e itens sem cliente/local.
- Exportação em **Excel com várias abas** (dados extraídos, dashboard, duplicidades) e em **CSV**.
- Mensagens de erro em linguagem simples, dizendo o que fazer: dividir o PDF, reexportar em TXT, enviar o arquivo original etc.
- Processamento adaptativo para relatório grande não travar o navegador.

## Privacidade

Tudo roda **localmente, no navegador**. O arquivo não é enviado para servidor nenhum, não precisa de login e não guarda cópia dos dados. Fechou a aba, acabou.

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

- **V36 (23/12/2026)** — correção na fronteira descrição × armazém: quando a descrição é longa e o número do armazém vem colado nela no PDF (ex.: descrição terminando em número), o armazém agora é recuperado em vez de vir vazio. Linhas normais não são alteradas.
- **V35** — versão anterior, base da documentação.
