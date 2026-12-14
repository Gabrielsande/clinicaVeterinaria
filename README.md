# Clínica Veterinária — Documentação do Banco de Dados

Projeto acadêmico de Banco de Dados que apresenta a estrutura de um sistema de clínica veterinária. O projeto inclui uma página web interativa com a documentação do modelo relacional, descrição das tabelas e exemplos de comandos SQL.

## Sobre o projeto

A proposta é organizar os dados de uma clínica veterinária, relacionando tutores, veterinários, animais e registros dos atendimentos e cuidados de saúde.

A documentação foi construída em HTML e apresenta:

- Diagrama entidade-relacionamento (DER);
- Estrutura e finalidade das tabelas;
- Campos, chaves primárias e estrangeiras;
- Exemplos de criação das tabelas;
- Comandos SQL de consulta e manipulação de dados;
- Explicações sobre os exemplos apresentados.

## Tabelas documentadas

O modelo possui oito tabelas:

| Tabela | Finalidade |
|---|---|
| `tutor` | Cadastro dos responsáveis pelos animais |
| `veterinario` | Cadastro dos profissionais veterinários |
| `animal` | Cadastro dos animais atendidos |
| `consulta` | Registro das consultas veterinárias |
| `medicamento` | Informações sobre medicamentos |
| `prescricao` | Registro das prescrições de medicamentos |
| `exames` | Registro dos exames realizados |
| `vacinas` | Histórico de vacinação dos animais |

## Tecnologias

- HTML5
- CSS3
- JavaScript
- MySQL — banco de dados relacional documentado
- MySQL Workbench — modelagem do banco (arquivo citado na documentação do projeto)

## Como visualizar

1. Baixe ou clone o repositório.
2. Abra o arquivo `index.html` em um navegador.
3. Navegue pela página para consultar o diagrama, as tabelas e os exemplos SQL.

Não é necessário instalar dependências para visualizar a página HTML.

## Estrutura do projeto

```text
clinicaVeterinaria/
└── index.html
```

> **Observação:** O ZIP analisado contém somente o `index.html`. A página menciona os arquivos `clinicaVeterinaria.sql` e `Grupo3_Tema5.mwb`, mas eles não estão incluídos nesse pacote. Para executar o banco no MySQL ou abrir o modelo no Workbench, será necessário disponibilizar esses arquivos.

## Projeto acadêmico

**Trabalho:** Banco de Dados — Grupo 3, Tema 5  
**Banco:** MySQL  
**Entidades documentadas:** 8 tabelas

## Autoria

A página documenta contribuições do Grupo 3, incluindo Gabriel Bandasz, Lucas Matheus Matos da Rosa e Pedro Flores, além da base inicial das tabelas `tutor` e `veterinario`.
