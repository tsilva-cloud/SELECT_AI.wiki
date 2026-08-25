# Arquitetura e segurança

## Fluxo lógico

```mermaid
flowchart TD
    A[Aplicação ou SQLcl] --> B[Usuário AI_POC na PDB]
    B --> C[DBMS_CLOUD_AI]
    C --> D[Perfil de IA]
    D --> E[OCI Generative AI<br/>São Paulo]
    C --> F[Índice vetorial Oracle]
    F --> G[Chunks e embeddings]
    G --> H[Arquivos no Object Storage<br/>Montréal]
```

O serviço de geração e o bucket podem estar em regiões diferentes. Cada endpoint precisa estar autorizado na ACL/ACE de rede e alcançável pela rede do banco.

## Quatro controles independentes

| Controle | Responde à pergunta | Evidência |
|---|---|---|
| Rota/DNS/egress | O host consegue chegar ao endpoint? | `curl` recebe resposta HTTP |
| TLS wallet | O banco confia no certificado? | `SSL_WALLET` e handshake válidos |
| ACE/ACL | O principal pode abrir HTTPS? | `DBA_HOST_ACES` |
| Credencial + IAM | A requisição OCI é assinada e autorizada? | chamada autenticada bem-sucedida |

Um `curl` com `404` pode ser um bom teste de rede: ele prova que DNS, rota e TLS chegaram ao serviço. Não valida a assinatura OCI.

## SSL wallet

O TDE wallet protege chaves do banco; o SSL wallet é usado para confiança TLS. São finalidades diferentes.

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;

SELECT property_name, property_value
FROM database_properties
WHERE property_name = 'SSL_WALLET';
```

No laboratório, o `SSL_WALLET` apontou para um diretório dedicado de `DBMS_CLOUD`, não para o TDE wallet.

## ACE de saída HTTPS

```sql
ALTER SESSION SET CONTAINER = PDBNOVO2;

SELECT host, lower_port, upper_port, principal, privilege
FROM dba_host_aces
WHERE principal = 'AI_POC'
ORDER BY host, privilege;
```

Endpoints usados no laboratório:

- `inference.generativeai.sa-saopaulo-1.oci.oraclecloud.com:443`
- `objectstorage.ca-montreal-1.oraclecloud.com:443`

As ACEs observadas concederam `HTTP` e `HTTP_PROXY` ao usuário do laboratório. Adapte ao padrão de segurança da organização.

## Credencial OCI nativa

A credencial deve existir no mesmo schema que executa `DBMS_CLOUD`/`DBMS_CLOUD_AI`.

```sql
SELECT credential_name, username, enabled
FROM user_credentials
WHERE credential_name = 'OCI_GENAI_CRED';
```

Teste de identidade sem OCI CLI:

```sql
SET SERVEROUTPUT ON

DECLARE
  l_response DBMS_CLOUD_TYPES.resp;
BEGIN
  l_response := DBMS_CLOUD.SEND_REQUEST(
    credential_name => 'OCI_GENAI_CRED',
    uri             => 'https://objectstorage.ca-montreal-1.oraclecloud.com/n/',
    method          => DBMS_CLOUD.METHOD_GET
  );

  DBMS_OUTPUT.PUT_LINE(DBMS_CLOUD.GET_RESPONSE_TEXT(l_response));
END;
/
```

Uma resposta com o namespace correto confirma que o banco conseguiu assinar a chamada. Use esse namespace — exatamente — nas URIs do bucket.

## Validação do bucket

```sql
SELECT object_name, bytes, last_modified
FROM DBMS_CLOUD.LIST_OBJECTS(
  credential_name => 'OCI_GENAI_CRED',
  location_uri    => 'https://objectstorage.ca-montreal-1.oraclecloud.com/n/<namespace>/b/<bucket>/o/'
)
ORDER BY object_name;
```

> [!WARNING]
> Acesso à Console OCI não prova, isoladamente, que a credencial armazenada no banco corresponde à mesma chave/API key nem que a URI usa o namespace correto.

## INHERIT PRIVILEGES

Execute as rotinas como o usuário proprietário do perfil e da credencial. Se surgir `ORA-06598`, revise a cadeia de execução e conceda apenas o privilégio mínimo ao principal adequado.

> [!CAUTION]
> Não use `GRANT INHERIT PRIVILEGES ON USER SYS ...` como atalho. Evite rodar o fluxo funcional como `SYS`.

Próximo passo: [[Laboratorio-RAG]].
