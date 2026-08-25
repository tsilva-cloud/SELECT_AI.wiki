# Select AI Agent

`DBMS_CLOUD_AI_AGENT` acrescenta orquestração: agentes usam ferramentas para cumprir tarefas, e times coordenam vários agentes.

```mermaid
flowchart TD
    T[Team] --> A1[Agente de triagem]
    T --> A2[Agente SQL]
    A1 --> X1[Ferramenta RAG]
    A2 --> X2[Ferramenta banco]
    X1 --> R[Resposta consolidada]
    X2 --> R
```

## Modelo mental

| Objeto | Responsabilidade |
|---|---|
| Tool | operação executável, como consultar RAG ou rodar uma função |
| Task | objetivo e instruções de uma etapa |
| Agent | persona/configuração que usa tools para executar tasks |
| Team | coordenação de múltiplos agentes |

## Descobrir a API real da sua build

Não assuma que exemplos de outra RU existem na sua versão. No laboratório, `LIST_TEAMS` e `DESCRIBE_TEAM` **não** estavam disponíveis; `GET_TEAM` e `RUN_TEAM` estavam.

```sql
SELECT procedure_name
FROM all_procedures
WHERE object_name = 'DBMS_CLOUD_AI_AGENT'
ORDER BY procedure_name;
```

Assinaturas:

```sql
SELECT object_name,
       overload,
       argument_name,
       position,
       data_type,
       in_out,
       defaulted
FROM all_arguments
WHERE package_name = 'DBMS_CLOUD_AI_AGENT'
  AND object_name IN (
    'CREATE_TOOL', 'CREATE_TASK', 'CREATE_AGENT',
    'CREATE_TEAM', 'GET_TEAM', 'RUN_TEAM', 'EXPORT_TEAM'
  )
ORDER BY object_name, overload, sequence;
```

## APIs observadas no laboratório

- `CREATE_TOOL`, `DESCRIBE_TOOL`
- `CREATE_TASK`
- `CREATE_AGENT`
- `CREATE_TEAM`, `GET_TEAM`, `RUN_TEAM`, `EXPORT_TEAM`
- rotinas de atualização, exclusão e habilitação correspondentes

> [!IMPORTANT]
> O package observado possuía dezenas de procedimentos/funções, mas a superfície muda com a RU. Gere o lab a partir de `ALL_PROCEDURES` e `ALL_ARGUMENTS`, não da memória de outra versão.

## Roteiro incremental

1. Criar uma tool somente leitura.
2. Validar a tool isoladamente.
3. Criar uma task curta e determinística.
4. Criar um agente com uma única responsabilidade.
5. Executar e observar o resultado.
6. Somente então criar um team.

## Controles para produção

- Tools sem DDL/DML por padrão.
- Allowlist de procedures e views.
- Timeout, limite de iterações e orçamento.
- Auditoria de entrada, decisão, ferramenta e saída.
- Aprovação humana para ações com efeito externo.
- Segregação de credenciais por domínio.

Consulte [[Troubleshooting]] antes de atribuir um erro à rede ou ao modelo.
