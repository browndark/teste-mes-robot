# Atividade de Teste com Robot Framework - Listagem de Meses

## Descrição da Atividade

Nesta atividade foi desenvolvido um arquivo de teste em Robot Framework que demonstra o uso de variáveis do tipo LISTA e impressão em console.

## Como Implementei

### 1. Arquivo de Teste Criado
**Arquivo:** `test_meses.robot`

### 2. Seção de Variáveis Globais

```robot
*** Variables ***
@{MESES}    janeiro    fevereiro    março    abril    maio    junho    julho    agosto    setembro    outubro    novembro    dezembro
```

**Explicação:** Criei uma variável do tipo lista (denotada pelo `@{MESES}`) contendo todos os 12 meses do ano em português.

### 3. Seção de Testes

```robot
*** Test Cases ***
Teste De Listagem De Meses
    Log To Console    \n=== IMPRIMINDO MESES DO ANO ===
    Log To Console    ${MESES}[0]
    Log To Console    ${MESES}[1]
    Log To Console    ${MESES}[2]
    Log To Console    ${MESES}[3]
    Log To Console    ${MESES}[4]
    Log To Console    ${MESES}[5]
    Log To Console    ${MESES}[6]
    Log To Console    ${MESES}[7]
    Log To Console    ${MESES}[8]
    Log To Console    ${MESES}[9]
    Log To Console    ${MESES}[10]
    Log To Console    ${MESES}[11]
    Log To Console    === FIM DA LISTAGEM ===
```

**Explicação:** 
- Criei um teste chamado "Teste De Listagem De Meses"
- Utilizei `Log To Console` para imprimir cada mês individualmente
- Acessei cada elemento da lista usando a sintaxe `${MESES}[índice]` (de 0 a 11)
- **Não utilizei FOR** como solicitado - imprimi cada mês um a um
- Adicionei mensagens de delimitação para melhor visualização

### 4. Estrutura Completa do Arquivo

```robot
*** Settings ***
Library    Collections

*** Variables ***
@{MESES}    janeiro    fevereiro    março    abril    maio    junho    julho    agosto    setembro    outubro    novembro    dezembro

*** Test Cases ***
Teste De Listagem De Meses
    Log To Console    \n=== IMPRIMINDO MESES DO ANO ===
    Log To Console    ${MESES}[0]
    Log To Console    ${MESES}[1]
    Log To Console    ${MESES}[2]
    Log To Console    ${MESES}[3]
    Log To Console    ${MESES}[4]
    Log To Console    ${MESES}[5]
    Log To Console    ${MESES}[6]
    Log To Console    ${MESES}[7]
    Log To Console    ${MESES}[8]
    Log To Console    ${MESES}[9]
    Log To Console    ${MESES}[10]
    Log To Console    ${MESES}[11]
    Log To Console    === FIM DA LISTAGEM ===
```

## Resultado da Execução

Os testes foram executados com sucesso! ✅

**Saída do Console:**
```
=== IMPRIMINDO MESES DO ANO ===
janeiro
fevereiro
março
abril
maio
junho
julho
agosto
setembro
outubro
novembro
dezembro
=== FIM DA LISTAGEM ===
```

**Status:** 
- ✅ 1 teste executado
- ✅ 1 teste passou
- ❌ 0 testes falharam

## Como Executar

Para rodar os testes, execute o comando:

```powershell
cd "c:\Users\bruno\Downloads\teste2"
robot test_meses.robot
```

## Arquivos Gerados

Após a execução, os seguintes arquivos são gerados automaticamente:
- `output.xml` - Saída em XML dos testes
- `log.html` - Log detalhado em HTML
- `report.html` - Relatório em HTML

## Conceitos Utilizados

1. **Variáveis de Lista (`@{}`)** - Coleções de valores em ordem
2. **Acesso por Índice** - `${VARIVEL}[índice]` para acessar elementos
3. **Log To Console** - Palavras-chave para imprimir mensagens no console
4. **Settings e Library** - Importação de bibliotecas (Collections)

## Conclusão

A atividade foi concluída com sucesso, demonstrando como:
- Criar variáveis do tipo lista em Robot Framework
- Acessar elementos individuais de uma lista
- Imprimir cada elemento um a um no console usando `Log To Console`
- Executar e validar os testes
