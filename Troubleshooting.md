# Troubleshooting

## Árvore rápida de diagnóstico

```mermaid
flowchart TD
    E[Erro] --> O{Objeto existe?}
    O -- Não --> I[Validar Home e catcon]
    O -- Sim --> H{Falha HTTP?}
    H -- 401/20401 --> C[Credencial, namespace e IAM]
    H -- 400 --> M[Modelo e parâmetros]
    H -- Não --> R{Resposta errada?}
    R -- SQL fictício --> V[Vincular índice e perfil]
    R -- Texto corrompido --> U[Configurar UTF-8]
```

## Matriz de erros do laboratório

| Sintoma | Causa provável | Correção aplicada |
|---|---|---|
| `ORA-04043: DBMS_CLOUD_AI does not exist` | família DBMS_CLOUD não instalada na PDB | executar os scripts oficiais com `catcon.pl` |
| Agent ausente no Home `23.26.0` | scripts não presentes naquele Home observado | usar Home/RU que contenha os scripts e reinstalar oficialmente |
| `ORA-20401` no Object Storage | URI com namespace incorreto ou cadeia de autenticação | consultar `/n/`, corrigir namespace e retestar |
| `ORA-06598` | `INHERIT PRIVILEGES` na cadeia de execução | executar como proprietário e ajustar privilégio mínimo; não usar SYS |
| HTTP 400 sobre `max_tokens` | modelo rejeita parâmetro enviado pela build | selecionar modelo compatível ou atualizar a RU/package |
| RAG inventa tabela `SUPORTE.DOCUMENTOS_SUPORTE` | pipeline entrou em NL2SQL sem recuperação efetiva | definir `vector_index_name`, habilitar acesso e reativar perfil |
| `ORA-00904` em `LIST_TEAMS` | rotina não existe na build | consultar `ALL_PROCEDURES`; usar API disponível |
| `ORA-00904` consultando `ALL_ARGUMENTS` | coluna errada | usar `OBJECT_NAME` para a rotina e `PACKAGE_NAME` para o package |
| `ORA-17041` ao digitar `?` | interrogação fora do literal/interpretada pelo cliente | colocar o prompt entre aspas simples |
| acentos aparecem como `?` | locale/charset do terminal | usar terminal UTF-8 e `NLS_LANG` compatível |

## Diagnóstico em camadas

### 1. Objetos

```sql
SELECT owner, object_name, object_type, status
FROM dba_objects
WHERE object_name LIKE 'DBMS_CLOUD%'
ORDER BY object_name, object_type;
```

### 2. Perfil ativo

```sql
SELECT DBMS_CLOUD_AI.GET_PROFILE() FROM dual;

SELECT profile_name, attribute_name, attribute_value
FROM user_cloud_ai_profile_attributes
ORDER BY profile_name, attribute_name;
```

### 3. Credencial

```sql
SELECT credential_name, username, enabled
FROM user_credentials;
```

### 4. Rede e ACE

```sql
SELECT host, lower_port, upper_port, principal, privilege
FROM dba_host_aces
WHERE principal = USER
ORDER BY host, privilege;
```

No host, um teste sem autenticação separa conectividade de autorização:

```bash
curl -sS -D - -o /dev/null --connect-timeout 15 \
  'https://objectstorage.ca-montreal-1.oraclecloud.com/n/<namespace>/b/<bucket>/o/'
```

### 5. API do package

```sql
SELECT object_name, argument_name, position, data_type, in_out, defaulted
FROM all_arguments
WHERE package_name = 'DBMS_CLOUD_AI'
  AND object_name = 'CREATE_VECTOR_INDEX'
ORDER BY overload, sequence;
```

### 6. RAG

```sql
SELECT COUNT(*) FROM "RAG_POC_INDEX$VECTAB";

SELECT attribute_name, attribute_value
FROM user_cloud_ai_profile_attributes
WHERE profile_name = 'RAG_POC_PROFILE'
ORDER BY attribute_name;
```

O índice pode existir e conter chunks, mas não ser usado pelo perfil. Confirme `vector_index_name`.

## Charset do terminal

```bash
export LANG=C.UTF-8
export LC_ALL=C.UTF-8
export NLS_LANG=AMERICAN_AMERICA.AL32UTF8
```

Reconecte o SQLcl depois de ajustar o ambiente.

## Regra de ouro

Isole uma camada por vez: **objeto → privilégio → ACE/TLS → assinatura OCI → modelo → perfil → índice → prompt**. Um único `ORA-20401` não permite concluir automaticamente que é IAM policy.
