
# Gerenciador de Escala de Cultos

![Versão](https://img.shields.io/badge/Versão-1.1.0-success)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows-blue)
![Status](https://img.shields.io/badge/Status-Homologado-success)
![Software](https://img.shields.io/badge/Software-Proprietário-orange)

## Sobre o projeto

Aplicação desktop desenvolvida para automatizar o gerenciamento e a elaboração de escalas mensais de cultos em instituições religiosas.

O projeto surgiu de uma necessidade real: reduzir o tempo dedicado à elaboração manual de escalas, evitar conflitos de funções e melhorar a organização das atividades da igreja.

A aplicação foi desenvolvida em Python, com interface gráfica, banco de dados local e instalador independente.

## Principais funcionalidades

- Cadastro e gerenciamento de membros.
- Importação de membros por arquivos Excel (.xls e .xlsx).
- Cadastro e gerenciamento de aptidões personalizadas.
- Geração automática de escalas mensais.
- Distribuição otimizada de participantes.
- Prevenção de duplicidade de funções no mesmo culto.
- Formação de duplas conforme os critérios definidos.
- Edição manual das escalas geradas.
- Gerenciamento de escalas anteriores.
- Cadastro mensal de anúncios.
- Editor de texto com formatação personalizada.
- Exportação em PDF e Excel.
- Modelos de exportação tradicional e moderno.
- Personalização da identidade visual da instituição.
- Backup e restauração de dados.
- Exclusão segura de membros.
- Controle de instância única da aplicação.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python 3.12 | Desenvolvimento da aplicação |
| CustomTkinter | Interface gráfica |
| SQLite | Banco de dados relacional |
| OpenPyXL | Manipulação de arquivos XLSX |
| xlrd | Leitura de arquivos XLS |
| ReportLab | Geração de documentos PDF |
| Pillow | Manipulação de imagens |
| PyInstaller | Empacotamento da aplicação |
| Inno Setup | Criação do instalador |
| PowerShell | Automação de tarefas de desenvolvimento |

## Arquitetura do sistema

O projeto utiliza uma arquitetura modular, com separação de responsabilidades entre:

- Interface gráfica.
- Regras de negócio.
- Persistência de dados.
- Algoritmos de geração de escalas.
- Importação de dados.
- Exportação de documentos.
- Segurança e recuperação de dados.
- 
### Diagrama da arquitetura

O diagrama abaixo apresenta uma visão conceitual dos principais componentes do sistema e do fluxo de informações entre seus módulos.

```mermaid
flowchart TD
    A[Usuário] --> B[Interface gráfica - CustomTkinter]
    B --> C[Regras de negócio - Python]
    C --> D[Gerenciamento de membros e aptidões]
    C --> E[Algoritmo de geração de escalas]
    C --> F[Gerenciamento de anúncios]
    D --> G[Persistência - SQLite]
    E --> G
    F --> G
    H[Importação Excel] --> D
    G --> I[Backup e restauração]
    E --> J[Exportação de documentos]
    F --> J
    J --> K[PDF - ReportLab]
    J --> L[Excel - OpenPyXL]
```


## Desafios técnicos solucionados

- Otimização da distribuição de membros com múltiplas aptidões.
- Prevenção de conflitos durante a geração de escalas.
- Preservação do histórico após exclusão de membros.
- Migração e versionamento do banco de dados.
- Integridade referencial.
- Validação de entradas.
- Prevenção de cadastros duplicados.
- Importação de arquivos Excel legados.
- Formatação de documentos em uma única página A4.
- Atualização do software sem perda de dados.
- Distribuição independente do ambiente de desenvolvimento.

## Segurança e confiabilidade

A aplicação possui mecanismos de proteção e recuperação de dados, incluindo:

- Backups preventivos.
- Validação de integridade do banco de dados.
- Confirmação de operações destrutivas.
- Controle de integridade referencial.
- Transações no banco de dados.
- Separação entre arquivos do aplicativo e dados do usuário.
- Prevenção de execução simultânea de múltiplas instâncias.

## Testes e homologação

O software passou por testes funcionais, de integração, persistência, recuperação de dados, instalação e atualização.

A versão 1.1.0 foi homologada em dois computadores Windows, incluindo testes de preservação de dados e funcionamento independente do ambiente de desenvolvimento.


## Demonstração

Capturas de tela da versão 1.1.0, executada em ambiente de testes.

### 1. Painel inicial

Visão geral do sistema, indicadores e atalhos para as principais funcionalidades.

![Painel inicial](screenshots/01-tela-inicial.png)

### 2. Gerenciamento de membros

Cadastro, pesquisa, filtros e gerenciamento de participantes.

![Membros](screenshots/02-membros.png)

### 3. Gerenciamento de aptidões

Organização das funções ministeriais e possibilidade de cadastrar novas aptidões.

![Aptidões](screenshots/03-aptidoes.png)

### 4. Importação de membros via Excel

Acesso ao recurso de importação de membros por arquivos XLS e XLSX.

![Importação Excel](screenshots/04-importacao-membros-excel.png)

### 5. Geração automática de escalas

Interface de planejamento mensal, configuração e edição de escalas.

![Geração de escalas](screenshots/05-geracao-escala.png)

### 6. Editor de anúncios mensais

Editor com seleção de fontes, tamanhos, alinhamento, negrito, itálico, sublinhado e organização em colunas.

![Editor de anúncios](screenshots/06-editor-anuncios.png)

### 7. Exportação de documentos

Seleção dos formatos PDF e Excel, com modelos tradicional e moderno em A4 paisagem.

![Exportação](screenshots/07-exportacao-pdf-excel.png)

### 8. Configurações

Personalização institucional e configuração da programação semanal.

![Configurações](screenshots/08-configuracoes.png)


As capturas de tela demonstrativas serão adicionadas nesta seção, utilizando exclusivamente dados fictícios.

## Status do projeto

- Versão atual: 1.1.0
- Plataforma: Windows
- Desenvolvimento: concluído
- Homologação: concluída
- Lançamento: dezembro de 2026

## Competências aplicadas

- Desenvolvimento de software.
- Programação em Python.
- Modelagem de banco de dados.
- Engenharia de software.
- Desenvolvimento de interfaces gráficas.
- Algoritmos de otimização.
- Segurança e integridade de dados.
- Testes e controle de qualidade.
- Empacotamento e distribuição de aplicações.

## Sobre este repositório

Este repositório possui finalidade exclusivamente demonstrativa e integra meu portfólio profissional.

O código-fonte, o instalador, os arquivos executáveis e os bancos de dados não são disponibilizados publicamente.

## Autor

**Luís César da Silva Alves**

Formado em Análise e Desenvolvimento de Sistemas.

## Direitos autorais

Copyright © 2026 Luís César da Silva Alves.

Todos os direitos reservados sobre o software.

