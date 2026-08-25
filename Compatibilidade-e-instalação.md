# Compatibilidade e instalação

## 26ai versus 23.26.x

**Oracle AI Database 26ai** é o nome comercial atual. A identificação técnica exibida pelo banco continua na linha `23.26.x`, por exemplo:

```text
Oracle AI Database 26ai EE Extreme Perf
Version 23.26.3.0.0
```

A Oracle posiciona o 26ai como substituto do 23ai entregue por Release Update, sem um upgrade tradicional de versão principal. Isso não significa que todo Oracle Home `23.26.x` possua exatamente os mesmos scripts.

## Evidência do laboratório

| Oracle Home | Versão | `DBMS_CLOUD_AI` | scripts do `DBMS_CLOUD_AI_AGENT` |
|---|---:|---:|---:|
| `dbhome_1` | `23.26.0.0.0` | encontrado | não encontrado no `grep` do laboratório |
| `dbhome_2` | `23.26.3.0.0` | encontrado | encontrado |

Comando de inspeção:

```bash
export ORACLE_HOME=/u02/app/oracle/product/23.0.0.0/dbhome_2
grep -ilE 'DBMS_CLOUD_AI|DBMS_CLOUD_AI_AGENT' \
  "$ORACLE_HOME"/rdbms/admin/*.sql
```

> [!CAUTION]
> Não copie manualmente scripts de outro Oracle Home. Use um Home/RU suportado e aplique o procedimento oficial. Em serviço gerenciado, alinhe patching e mudança de Home com o fluxo do serviço.

## Instalação da família DBMS_CLOUD

Execute com o usuário do software Oracle, apontando para o **Oracle Home que será usado pelo banco**.

```bash
export ORACLE_HOME=/u02/app/oracle/product/23.0.0.0/dbhome_2
export PATH="$ORACLE_HOME/perl/bin:$ORACLE_HOME/bin:$PATH"
cd "$ORACLE_HOME/rdbms/admin"

mkdir -p /tmp/dbms_cloud_install

perl catcon.pl \
  -u SYS \
  --force_pdb_mode 'READ WRITE' \
  -b catclouduser \
  -d "$ORACLE_HOME/rdbms/admin" \
  -l /tmp/dbms_cloud_install \
  catclouduser.sql

perl catcon.pl \
  -u SYS \
  --force_pdb_mode 'READ WRITE' \
  -b dbms_cloud_install \
  -d "$ORACLE_HOME/rdbms/admin" \
  -l /tmp/dbms_cloud_install \
  dbms_cloud_install.sql
```

O primeiro script cria/configura o usuário comum de serviço. O segundo instala os packages nos contêineres selecionados. Guarde e revise os logs do `catcon.pl`.

> [!NOTE]
> O procedimento oficial é idempotente. A documentação orienta reaplicá-lo quando um novo deployment de `DBMS_CLOUD` acompanhar uma RU.

## Validação por PDB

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

Resultado esperado: package e package body `VALID`, normalmente sob `C##CLOUD$SERVICE`, além de sinônimos públicos.

Cheque componentes inválidos:

```sql
SELECT owner, object_name, object_type
FROM dba_objects
WHERE status = 'INVALID'
  AND owner = 'C##CLOUD$SERVICE'
ORDER BY object_type, object_name;
```

## Privilégios mínimos do usuário de laboratório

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

Conceda apenas o necessário para o caso de uso. Nunca publique senhas, chaves privadas ou OCIDs pessoais em scripts ou na Wiki.

## Critério de aceite

- [ ] O banco usa o Oracle Home esperado.
- [ ] Os scripts existem no Home.
- [ ] Os dois passos do `catcon.pl` terminaram sem erros relevantes.
- [ ] Packages e bodies estão `VALID` na PDB alvo.
- [ ] O usuário de aplicação possui somente os privilégios necessários.

Próximo passo: [[Arquitetura-e-Seguranca]].
