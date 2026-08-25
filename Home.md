# Oracle AI Database 26ai no Exadata Exascale

> Guia único para instalação e configuração de `DBMS_CLOUD`, `DBMS_CLOUD_AI` e `DBMS_CLOUD_AI_AGENT`, integração com OCI Generative AI, NL2SQL, RAG e agentes.

---

## Painel executivo

| Item | Ambiente validado |
|---|---|
| Plataforma | Exadata Database Service on Exascale |
| Banco | Oracle AI Database 26ai EE Extreme Performance |
| Versão técnica | `23.26.3.0.0` |
| PDB do laboratório | `PDBNOVO2` |
| Usuário | `AI_POC` |
| Geração | OCI Generative AI — São Paulo |
| Documentos RAG | OCI Object Storage — Montréal |
| Índice RAG | `RAG_POC_INDEX` — 14 chunks |
| Resultado | `SELECT AI NARRATE` respondeu com fontes |

```mermaid
flowchart LR
    U[Usuário ou aplicação] --> S[SELECT AI]
    S --> DB[Oracle AI Database 26ai]
    DB --> V[Índice vetorial Oracle]
    DB --> G[OCI Generative AI<br/>São Paulo]
    V --> O[Object Storage<br/>Montréal]
```

## Sumário

1. [Conceitos principais](#1-conceitos-principais)
2. [Versão e disponibilidade dos packages](#2-versão-e-disponibilidade-dos-packages)
3. [Instalação com catcon.pl](#3-instalação-com-catconpl)
4. [SSL wallet e entidades certificadoras](#4-ssl-wallet-e-entidades-certificadoras)
5. [ACEs, rede e privilégios](#5-aces-rede-e-privilégios)
6. [Credencial OCI e testes](#6-credencial-oci-e-testes)
7. [SELECT AI e NL2SQL](#7-select-ai-e-nl2sql)
8. [Laboratório RAG](#8-laboratório-rag)
9. [DBMS_CLOUD_AI_AGENT](#9-dbms_cloud_ai_agent)
10. [Troubleshooting](#10-troubleshooting)
11. [Checklist de produção](#11-checklist-de-produção)
12. [Referências](#12-referências)

---

## 1. Conceitos principais

| Componente | Responsabilidade |
|---|---|
| `DBMS_CLOUD` | Credenciais, chamadas HTTPS e acesso a serviços de nuvem |
| `DBMS_CLOUD_AI` | Perfis de IA, `SELECT AI`, NL2SQL e índices vetoriais |
| `DBMS_CLOUD_AI_AGENT` | Tools, tasks, agents e teams |
| SSL wallet | Cadeia de confiança TLS para endpoints HTTPS |
| ACE/ACL | Permissão de saída de rede para usuário/role do banco |
| OCI Credential | Assinatura e autenticação das requisições OCI |
| IAM Policy | Autorização para acessar o recurso OCI |

Uma chamada só funciona quando todas as camadas estão corretas:

```mermaid
flowchart LR
    N[Rota e DNS] --> T[TLS e CAs]
    T --> A[ACE]
    A --> C[Credencial]
    C --> I[IAM Policy]
    I --> M[Modelo ou objeto]
```

---

## 2. Versão e disponibilidade dos packages

**Oracle AI Database 26ai** é o nome comercial. A identificação técnica continua na linha `23.26.x`:

```text
Oracle AI Database 26ai EE Extreme Perf
Version 23.26.3.0.0
```

Segundo a documentação do 26ai, a partir da linha `23.7` os scripts da família `DBMS_CLOUD` são distribuídos no Oracle Home, mas os packages não são necessariamente pré-instalados. A instalação manual e a configuração de usuários continuam necessárias.

### Evidência do laboratório

| Oracle Home | Versão | `DBMS_CLOUD_AI` | scripts do Agent |
|---|---:|---:|---:|
| `dbhome_1` | `23.26.0.0.0` | encontrado | não encontrado no `grep` executado |
| `dbhome_2` | `23.26.3.0.0` | encontrado | encontrado |

```bash
export ORACLE_HOME=/u02/app/oracle/product/23.0.0.0/dbhome_2
grep -ilE 'DBMS_CLOUD_AI|DBMS_CLOUD_AI_AGENT' \
  "$ORACLE_HOME"/rdbms/admin/*.sql
```

> [!IMPORTANT]
> Isso é evidência deste laboratório, não uma regra universal para toda instalação `23.26.0`. Confirme os arquivos no Oracle Home e as notas da RU do seu ambiente.

> [!CAUTION]
> Não copie scripts manualmente entre Oracle Homes. Use um Home/RU suportado e o instalador oficial.

---

## 3. Instalação com catcon.pl

A família é instalada em `C##CLOUD$SERVICE`, schema comum bloqueado para login direto.

Execute com o usuário do software Oracle e com o Oracle Home correto:

```bash
export ORACLE_HOME=/u02/app/oracle/product/23.0.0.0/dbhome_2
export PATH="$ORACLE_HOME/perl/bin:$ORACLE_HOME/bin:$PATH"
mkdir -p /tmp/dbms_cloud_install

"$ORACLE_HOME/perl/bin/perl" \
  "$ORACLE_HOME/rdbms/admin/catcon.pl" \
  -u SYS \
  --force_pdb_mode 'READ WRITE' \
  -b catclouduser \
  -d "$ORACLE_HOME/rdbms/admin" \
  -l /tmp/dbms_cloud_install \
  catclouduser.sql

"$ORACLE_HOME/perl/bin/perl" \
  "$ORACLE_HOME/rdbms/admin/catcon.pl" \
  -u SYS \
  --force_pdb_mode 'READ WRITE' \
  -b dbms_cloud_install \
  -d "$ORACLE_HOME/rdbms/admin" \
  -l /tmp/dbms_cloud_install \
  dbms_cloud_install.sql
```

O primeiro script cria/configura o schema comum. O segundo instala os packages. Revise todos os logs gerados.

> [!NOTE]
> O procedimento é idempotente. Quando uma RU trouxer uma nova implantação de `DBMS_CLOUD`, a Oracle orienta executar novamente o instalador nas PDBs que usam a família.

### Validar na PDB

```sql
ALTER SESSION SET CONTAINER = PDBNOVO2;

SELECT owner, object_name, object_type, status
FROM dba_objects
WHERE object_name IN (
  'DBMS_CLOUD',
  'DBMS_CLOUD_AI',
  'DBMS_CLOUD_AI_AGENT'
)
ORDER BY object_name, object_type;
```

Verifique também objetos inválidos:

```sql
SELECT owner, object_name, object_type
FROM dba_objects
WHERE owner = 'C##CLOUD$SERVICE'
  AND status = 'INVALID'
ORDER BY object_type, object_name;
```

---

## 4. SSL wallet e entidades certificadoras

Esta é uma etapa independente da instalação dos packages. O wallet TDE protege as chaves do banco; o **SSL wallet** armazena certificados confiáveis para chamadas HTTPS.

### 4.1 Primeiro: descobrir se o serviço já configurou o wallet

No `CDB$ROOT`:

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;

SELECT property_name, property_value
FROM database_properties
WHERE property_name IN ('SSL_WALLET', 'HTTP_PROXY');
```

No laboratório Exascale, o resultado foi:

```text
SSL_WALLET = /var/opt/oracle/dbaas_acfs/DB26AI/dbms_cloud_ssl
```

Isso significa que existe um wallet TLS próprio do `DBMS_CLOUD`. Ele não é o wallet TDE mostrado em `V$ENCRYPTION_WALLET`.

Como usuário `oracle`, valide o conteúdo:

```bash
export SSL_WALLET_DIR=/var/opt/oracle/dbaas_acfs/DB26AI/dbms_cloud_ssl

ls -l "$SSL_WALLET_DIR"
orapki wallet display -wallet "$SSL_WALLET_DIR"
```

Procure por `Trusted Certificates` e pelos arquivos `cwallet.sso`/`ewallet.p12`.

> [!WARNING]
> Em Exadata Database Service, não recrie nem sobrescreva automaticamente um wallet existente sob `/var/opt/oracle`. Ele pode ser gerenciado pelo serviço. Se as chamadas HTTPS já funcionam, reutilize-o. Qualquer alteração deve seguir change control, backup e orientação do serviço/suporte.

### 4.2 Quando baixar e importar as CAs

Em banco customer-managed, wallet inexistente ou cadeia TLS ausente, a documentação determina a instalação manual dos certificados. As CAs não fazem parte da distribuição do Oracle Database.

A Oracle publica o pacote `dbc_certs.tar` na página oficial:

- [Create SSL Wallet with Certificates — Oracle Database 26ai](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/create-ssl-wallet-with-certificates.html)
- [Download direto do pacote dbc_certs.tar](https://objectstorage.us-phoenix-1.oraclecloud.com/p/KB63IAuDCGhz_azOVQ07Qa_mxL3bGrFh1dtsltreRJPbmb-VwsH2aQ4Pur2ADBMA/n/adwcdemo/b/CERTS/o/dbc_certs.tar)

> [!NOTE]
> O endereço direto pode ser atualizado pela Oracle. Se expirar, use sempre o link publicado na documentação oficial.

Download e extração:

```bash
mkdir -p /home/oracle/dbc
cd /home/oracle/dbc

curl -fL \
  -o dbc_certs.tar \
  'https://objectstorage.us-phoenix-1.oraclecloud.com/p/KB63IAuDCGhz_azOVQ07Qa_mxL3bGrFh1dtsltreRJPbmb-VwsH2aQ4Pur2ADBMA/n/adwcdemo/b/CERTS/o/dbc_certs.tar'

tar -tf dbc_certs.tar
tar -xf dbc_certs.tar
find /home/oracle/dbc -type f -name '*.cer' -print
sha256sum dbc_certs.tar
```

O `sha256sum` serve para registrar exatamente o arquivo usado na mudança; compare com um valor aprovado internamente quando houver.

### 4.3 Criar um novo wallet customer-managed

Escolha um diretório persistente, protegido e acessível por todos os nós RAC. O exemplo oficial utiliza um common store:

```bash
export SSL_WALLET_DIR=/u01/app/oracle/dcs/commonstore/wallets/ssl

mkdir -p "$SSL_WALLET_DIR"
chmod 700 "$SSL_WALLET_DIR"

orapki wallet create \
  -wallet "$SSL_WALLET_DIR" \
  -auto_login
```

Sem `-pwd` na linha de comando, informe a senha quando solicitada, evitando gravá-la no histórico ou expô-la na lista de processos.

Importe todos os certificados como confiáveis:

```bash
for cert in /home/oracle/dbc/*.cer
do
  orapki wallet add \
    -wallet "$SSL_WALLET_DIR" \
    -trusted_cert \
    -cert "$cert"
done
```

Se o ambiente já possui um wallet customer-managed válido, não execute `wallet create`; apenas adicione as CAs ausentes ao wallet existente.

### 4.4 Alternativa: obter a cadeia diretamente do endpoint

Versões recentes do `orapki` suportam `-from_uri`:

```bash
orapki wallet add \
  -wallet "$SSL_WALLET_DIR" \
  -trusted_cert \
  -from_uri https://objectstorage.ca-montreal-1.oraclecloud.com

orapki wallet add \
  -wallet "$SSL_WALLET_DIR" \
  -trusted_cert \
  -from_uri https://inference.generativeai.sa-saopaulo-1.oci.oraclecloud.com
```

Use essa alternativa somente após validar que o endpoint e a cadeia apresentada são os esperados pela organização. Para uma baseline Oracle ampla, prefira o pacote oficial.

### 4.5 Validar o wallet

```bash
orapki wallet display -wallet "$SSL_WALLET_DIR"
ls -l "$SSL_WALLET_DIR"/cwallet.sso "$SSL_WALLET_DIR"/ewallet.p12
```

Em RAC, confirme que todos os nós enxergam os mesmos arquivos ou possuem cópias equivalentes.

### 4.6 Registrar o wallet no banco

No `CDB$ROOT`:

```sql
ALTER DATABASE PROPERTY SET
  SSL_WALLET = '/u01/app/oracle/dcs/commonstore/wallets/ssl';

SELECT property_name, property_value
FROM database_properties
WHERE property_name = 'SSL_WALLET';
```

No Exascale do laboratório, mantenha o caminho já configurado pelo serviço, salvo orientação formal para alterá-lo.

---

## 5. ACEs, rede e privilégios

Ter certificados confiáveis não libera a saída de rede. A PDB também precisa de ACEs para os endpoints e para o principal que invoca o package.

### Endpoints do laboratório

- `objectstorage.ca-montreal-1.oraclecloud.com:443`
- `inference.generativeai.sa-saopaulo-1.oci.oraclecloud.com:443`

Exemplo restritivo para `AI_POC`, executado como administrador na PDB:

```sql
BEGIN
  DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
    host       => 'objectstorage.ca-montreal-1.oraclecloud.com',
    lower_port => 443,
    upper_port => 443,
    ace         => XS$ACE_TYPE(
      privilege_list => XS$NAME_LIST('http', 'http_proxy'),
      principal_name => 'AI_POC',
      principal_type => XS_ACL.PTYPE_DB
    )
  );

  DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
    host       => 'inference.generativeai.sa-saopaulo-1.oci.oraclecloud.com',
    lower_port => 443,
    upper_port => 443,
    ace         => XS$ACE_TYPE(
      privilege_list => XS$NAME_LIST('http', 'http_proxy'),
      principal_name => 'AI_POC',
      principal_type => XS_ACL.PTYPE_DB
    )
  );
END;
/
```

Quando aplicável ao modelo de uso do wallet, conceda acesso ao wallet:

```sql
BEGIN
  DBMS_NETWORK_ACL_ADMIN.APPEND_WALLET_ACE(
    wallet_path => 'file:/var/opt/oracle/dbaas_acfs/DB26AI/dbms_cloud_ssl',
    ace         => XS$ACE_TYPE(
      privilege_list => XS$NAME_LIST(
        'use_client_certificates',
        'use_passwords'
      ),
      principal_name => 'AI_POC',
      principal_type => XS_ACL.PTYPE_DB
    )
  );
END;
/
```

Valide:

```sql
SELECT host, lower_port, upper_port, principal, privilege
FROM dba_host_aces
WHERE principal IN ('AI_POC', 'C##CLOUD$SERVICE')
ORDER BY principal, host, privilege;
```

### Privilégios do usuário

```sql
CREATE USER ai_poc IDENTIFIED BY "<senha-forte>"
  DEFAULT TABLESPACE users
  TEMPORARY TABLESPACE temp
  QUOTA 2G ON users;

GRANT CREATE SESSION, CREATE TABLE, CREATE PROCEDURE TO ai_poc;
GRANT EXECUTE ON dbms_cloud TO ai_poc;
GRANT EXECUTE ON dbms_cloud_ai TO ai_poc;
GRANT EXECUTE ON dbms_cloud_ai_agent TO ai_poc;
```

> [!CAUTION]
> Não use `SYS` para executar o fluxo funcional e não conceda `INHERIT PRIVILEGES ON USER SYS` como correção genérica para `ORA-06598`.

---

## 6. Credencial OCI e testes

A credencial deve existir no schema que executa as chamadas:

```sql
SELECT credential_name, username, enabled
FROM user_credentials
WHERE credential_name = 'OCI_GENAI_CRED';
```

### Teste da assinatura sem OCI CLI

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

A resposta deve retornar o namespace correto. Use exatamente esse valor nas URIs do Object Storage.

### Listar objetos

```sql
SELECT object_name, bytes, last_modified
FROM DBMS_CLOUD.LIST_OBJECTS(
  credential_name => 'OCI_GENAI_CRED',
  location_uri    => 'https://objectstorage.ca-montreal-1.oraclecloud.com/n/<namespace>/b/RAG-TESTE/o/'
)
ORDER BY object_name;
```

Um `curl` que recebe HTTP `404` prova DNS, rota e TLS até o serviço, mas não valida a assinatura OCI:

```bash
curl -sS -D - -o /dev/null --connect-timeout 15 \
  'https://objectstorage.ca-montreal-1.oraclecloud.com/n/<namespace>/b/RAG-TESTE/o/'
```

---

## 7. SELECT AI e NL2SQL

Não é necessário criar um perfil por tabela. Crie perfis por domínio de negócio e exponha views curadas.

| Ação | Resultado |
|---|---|
| `SHOWSQL` | gera e mostra o SQL |
| `RUNSQL` | gera e executa o SQL |
| `NARRATE` | narra o resultado em linguagem natural |
| `CHAT` | conversa geral com a LLM |

```sql
EXEC DBMS_CLOUD_AI.SET_PROFILE('VENDAS_AI');

SELECT AI SHOWSQL
'Quais produtos tiveram pedidos acima de 500?';

SELECT AI RUNSQL
'Quais produtos tiveram pedidos acima de 500?';

SELECT AI NARRATE
'Resuma as vendas por categoria.';
```

Coloque sempre o prompt entre aspas simples. Um `?` fora do literal pode ser interpretado pelo cliente como parâmetro e causar `ORA-17041`.

### Estratégia para muitas tabelas

| Estratégia | Avaliação |
|---|---|
| Um perfil por tabela | difícil de administrar |
| Um perfil com todo o schema | aumenta ambiguidade e exposição |
| Um perfil por domínio | recomendado |
| Views semânticas por domínio | melhor governança |

---

## 8. Laboratório RAG

RAG transforma a pergunta em embedding, recupera chunks semanticamente próximos e fornece esses trechos à LLM para gerar uma resposta fundamentada.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant D as DBMS_CLOUD_AI
    participant V as Índice vetorial
    participant L as OCI GenAI
    U->>D: SELECT AI NARRATE
    D->>L: embedding da pergunta
    D->>V: busca por similaridade
    V-->>D: chunks e fontes
    D->>L: pergunta mais contexto
    L-->>D: resposta fundamentada
    D-->>U: resposta e Sources
```

### Perfil RAG

```sql
BEGIN
  DBMS_CLOUD_AI.CREATE_PROFILE(
    profile_name => 'RAG_POC_PROFILE',
    attributes   => q'~{
      "provider": "oci",
      "credential_name": "OCI_GENAI_CRED",
      "region": "sa-saopaulo-1",
      "model": "cohere.command-a-03-2025",
      "embedding_model": "cohere.embed-multilingual-v3.0",
      "oci_compartment_id": "<compartment_ocid>"
    }~'
  );
END;
/
```

### Índice vetorial

```sql
BEGIN
  DBMS_CLOUD_AI.CREATE_VECTOR_INDEX(
    index_name => 'RAG_POC_INDEX',
    attributes => q'~{
      "vector_db_provider": "oracle",
      "location": "https://objectstorage.ca-montreal-1.oraclecloud.com/n/<namespace>/b/RAG-TESTE/o/",
      "object_storage_credential_name": "OCI_GENAI_CRED",
      "profile_name": "RAG_POC_PROFILE",
      "chunk_size": 200,
      "chunk_overlap": 20,
      "match_limit": 5,
      "similarity_threshold": 0.5,
      "vector_distance_metric": "COSINE"
    }~',
    status              => 'ENABLED',
    description         => 'Índice RAG do laboratório',
    wait_for_completion => TRUE
  );
END;
/
```

### Vincular, habilitar e testar

```sql
BEGIN
  DBMS_CLOUD_AI.SET_ATTRIBUTE(
    profile_name    => 'RAG_POC_PROFILE',
    attribute_name  => 'vector_index_name',
    attribute_value => 'RAG_POC_INDEX'
  );

  DBMS_CLOUD_AI.ENABLE_DATA_ACCESS();
END;
/

EXEC DBMS_CLOUD_AI.CLEAR_PROFILE;
EXEC DBMS_CLOUD_AI.SET_PROFILE('RAG_POC_PROFILE');

SELECT AI NARRATE
'Qual é o horário de atendimento informado nos documentos?';
```

O resultado deve responder com base nos documentos e apresentar `Sources`.

```sql
SELECT COUNT(*) AS quantidade_chunks
FROM "RAG_POC_INDEX$VECTAB";
```

No laboratório foram gerados 14 chunks para três arquivos de texto.

---

## 9. DBMS_CLOUD_AI_AGENT

O Agent acrescenta ferramentas, tarefas, agentes e times ao pipeline.

```mermaid
flowchart TD
    T[Team] --> A1[Agente de triagem]
    T --> A2[Agente SQL]
    A1 --> X1[Tool RAG]
    A2 --> X2[Tool de banco]
    X1 --> R[Resposta consolidada]
    X2 --> R
```

Descubra a API real da RU instalada:

```sql
SELECT procedure_name
FROM all_procedures
WHERE object_name = 'DBMS_CLOUD_AI_AGENT'
ORDER BY procedure_name;
```

```sql
SELECT object_name, overload, argument_name, position,
       data_type, in_out, defaulted
FROM all_arguments
WHERE package_name = 'DBMS_CLOUD_AI_AGENT'
ORDER BY object_name, overload, sequence;
```

No laboratório, `LIST_TEAMS` e `DESCRIBE_TEAM` não existiam. Foram encontradas APIs como `CREATE_TOOL`, `CREATE_TASK`, `CREATE_AGENT`, `CREATE_TEAM`, `GET_TEAM`, `RUN_TEAM` e `EXPORT_TEAM`.

Não copie exemplos de outra RU sem validar `ALL_PROCEDURES` e `ALL_ARGUMENTS`.

---

## 10. Troubleshooting

| Sintoma | Causa provável | Ação |
|---|---|---|
| `ORA-04043` | package não instalado na PDB | validar Home e executar `catcon.pl` |
| `ORA-29024` ou falha TLS | CA ausente/expirada no SSL wallet | exibir wallet, importar cadeia e retestar |
| `ORA-28759` | wallet/caminho inacessível | validar `SSL_WALLET`, permissões e arquivos |
| `ORA-24247` | ACE ausente | conceder ACE ao host e principal corretos |
| `ORA-20401` | credencial, namespace, IAM ou ACE | testar cada camada separadamente |
| `ORA-06598` | cadeia de `INHERIT PRIVILEGES` | executar como proprietário e revisar privilégio mínimo |
| HTTP 400 `max_tokens` | modelo incompatível com parâmetros enviados | escolher modelo compatível ou atualizar RU/package |
| RAG gera tabela fictícia | índice não vinculado/recuperação não usada | definir `vector_index_name` e reativar perfil |
| `ORA-00904` em Agent | rotina ausente na build | consultar dicionário e usar API disponível |
| acentos aparecem como `?` | locale do terminal | usar UTF-8 |

### Charset

```bash
export LANG=C.UTF-8
export LC_ALL=C.UTF-8
export NLS_LANG=AMERICAN_AMERICA.AL32UTF8
```

### Ordem de diagnóstico

```text
Objetos → wallet/CA → ACE → rota → credencial → IAM → modelo → perfil → índice → prompt
```

---

## 11. Checklist de produção

### Plataforma

- [ ] Oracle Home e RU homologados.
- [ ] Scripts presentes no Home ativo.
- [ ] Logs do `catcon.pl` revisados.
- [ ] Packages e bodies `VALID` nas PDBs alvo.
- [ ] Runbook pós-RU definido.

### TLS e rede

- [ ] `SSL_WALLET` aponta para o diretório correto.
- [ ] Wallet possui auto-login e cadeia de CAs aprovada.
- [ ] Certificados e expiração são monitorados.
- [ ] Wallet é acessível em todos os nós RAC.
- [ ] Alterações em wallet gerenciado seguem change control.
- [ ] ACEs limitadas a principais, hosts e porta 443 necessários.
- [ ] Proxy configurado somente se exigido.

### Identidade

- [ ] Usuário de serviço dedicado; aplicação não usa `SYS`.
- [ ] Credenciais separadas por ambiente.
- [ ] Chaves rotacionadas e fora do Git.
- [ ] IAM limitado ao compartment e recursos necessários.
- [ ] Nenhum privilégio amplo sobre `SYS`.

### NL2SQL, RAG e Agent

- [ ] Perfis organizados por domínio.
- [ ] Views curadas protegem dados sensíveis.
- [ ] `SHOWSQL` utilizado em homologação.
- [ ] RAG avaliado com perguntas e respostas de referência.
- [ ] Fontes aparecem nas respostas.
- [ ] Tools do Agent são somente leitura por padrão.
- [ ] Ações externas exigem aprovação humana.
- [ ] Latência, erros, tokens e qualidade são monitorados.

---

## 12. Referências

- [DBMS_CLOUD Family of Packages](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/dbms_cloud-family-packages.html)
- [Installing DBMS_CLOUD](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/installing-dbms_cloud.html)
- [Create SSL Wallet with Certificates](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/create-ssl-wallet-with-certificates.html)
- [Configure the Database with ACEs for DBMS_CLOUD](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/configure-dateabase-aces-for-dbms_cloud.html)
- [Configure ACEs for a User or Role](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/configure-aces-user-role-use-dbms_cloud.html)
- [Verify Configuration of DBMS_CLOUD](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/verify-configuration-dbms_cloud.html)
- [DBMS_CLOUD_AI package](https://docs.oracle.com/en/database/oracle/oracle-database/26/arpls/dbms_cloud_ai1.html)
- [SELECT AI RAG](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/select-ai-retrieval-augmented-generation.html)
- [Use the AI keyword](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/use-ai-keyword-enter-prompts.html)
- [DBMS_CLOUD_AI_AGENT package](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/dbms_cloud_ai_agent1.html)
- [Oracle AI Database 26ai](https://www.oracle.com/database/ai-native-database-26ai/)

---

> Este material representa um laboratório técnico. Senhas, chaves, OCIDs e namespaces reais foram removidos. Valide sempre a documentação e a RU do ambiente antes de aplicar em produção.
