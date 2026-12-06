# Resolv

**Automatização de rotinas de suporte e contingências de caixa.**

Projeto desenvolvido por **Fagner Sorato** a partir de necessidades da rotina de suporte na empresa em que trabalha. A proposta é reunir etapas de atendimento em uma ferramenta e facilitar a resolução das ocorrências.

Este repositório apresenta o projeto por meio de imagens e de um aplicativo demonstrativo compilado. Os prints são da **versão demonstrativa**, recriada com dados fictícios. O desenho do painel não deve ser interpretado como uma captura da versão operacional da empresa.

![Painel demonstrativo do Resolv](prints/01-painel-resolv.png)

## O problema e a solução

Ocorrências de caixa exigem verificações e intervenções em etapas diferentes. O Resolv reúne rotinas de correção, reprocessamento, backup e instalação para organizar esse atendimento.

Segundo a experiência do autor no uso da ferramenta, a automatização tornou a resolução desses chamados mais ágil. Não são apresentadas métricas quantitativas de redução de tempo.

## Funções representadas

| Área | Funções |
|---|---|
| Correções | Correção de XML; cupom com 2 chaves; reprocessamento de cupons |
| Backup | CAPL - Realização do bkp |
| Instaladores | Banco a banco; NFX; Sistema Slackware; Sistema Ubuntu |

## Experimentar a demonstração

[**Baixar Resolv Demo para Windows x64**](demo/Resolv-Demo-Windows-x64.zip?raw=true)

1. Extraia o arquivo ZIP.
2. Abra `Resolv-Demo.exe`.
3. Explore as áreas e use **Simular execução** para visualizar o fluxo de exemplo.

Requisitos: Windows 10/11 x64 e **.NET Desktop Runtime 10 x64**. O runtime está disponível no [site oficial da Microsoft](https://dotnet.microsoft.com/pt-br/download/dotnet/10.0), na seção de execução de aplicativos de área de trabalho.

A demonstração funciona offline. Não requer cadastro, credenciais, instalação de bancos ou acesso a ambientes da empresa. As simulações e o histórico ficam somente na memória e são reiniciados ao fechar o aplicativo.

## Prints da demonstração

### Instaladores

![Instaladores do Resolv com dados fictícios](prints/02-instaladores.png)

### Correção de XML

![Fluxo demonstrativo de correção de XML](prints/03-correcao-xml.png)

### Backup CAPL

![Fluxo demonstrativo de backup CAPL](prints/04-backup-capl.png)

## Sobre esta publicação

O código-fonte da versão utilizada na empresa não está disponível neste repositório. O aplicativo para download foi produzido separadamente para apresentação: ele contém apenas interface e resultados fictícios.

Não são publicados credenciais, dados de clientes, configurações, rotinas executáveis ou arquivos internos da empresa. A demonstração não executa correções, instalações, consultas fiscais nem backups reais.

Autor: **Fagner Sorato** · [LinkedIn](https://www.linkedin.com/in/fagner-sorato/)