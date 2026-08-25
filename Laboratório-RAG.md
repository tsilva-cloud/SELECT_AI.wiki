# Laboratório RAG

RAG combina recuperação semântica e geração. A pergunta é convertida em embedding, comparada aos chunks do índice e os trechos relevantes são enviados à LLM para produzir uma resposta fundamentada.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant D as DBMS_CLOUD_AI
    participant V as Índice vetorial
    participant L as OCI GenAI
    U->>D: SELECT AI NARRATE
    D->>L: embedding da pergunta
    D->>V: busca por similaridade
    V-->>D: chunks + fontes
    D->>L: pergunta + contexto
    L-->>D: resposta em linguagem natural
    D-->>U: resposta + Sources
```

## Pré-requisitos

- `DBMS_CLOUD` e `DBMS_CLOUD_AI` válidos.
- Usuário conectado diretamente à PDB.
- Credencial OCI válida no schema.
- ACEs para Object Storage Montréal e Generative AI São Paulo.
- Bucket com documentos legíveis.
- Modelo de embedding disponível na região escolhida.

## 1. Verificar os documentos

```sql
SELECT object_name, bytes, last_modified
FROM DBMS_CLOUD.LIST_OBJECTS(
  credential_name => 'OCI_GENAI_CRED',
  location_uri    => 'https://objectstorage.ca-montreal-1.oraclecloud.com/n/<namespace>/b/RAG-TESTE/o/'
)
ORDER BY object_name;
```

Arquivos usados no laboratório:

- `horario_atendimento.txt`
- `politica_suporte.txt`
- `escalonamento_incidentes.txt`

## 2. Criar o perfil RAG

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

Escolha modelos disponíveis e compatíveis com o provider/versão do package. No laboratório, um modelo OpenAI-compatible recusou `max_tokens`; o modelo Cohere acima funcionou com essa build.

## 3. Criar o índice vetorial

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

`wait_for_completion => TRUE` torna a chamada síncrona; ela pode demorar enquanto documentos são lidos, fragmentados e vetorizados.

## 4. Vincular o índice ao perfil

```sql
BEGIN
  DBMS_CLOUD_AI.SET_ATTRIBUTE(
    profile_name    => 'RAG_POC_PROFILE',
    attribute_name  => 'vector_index_name',
    attribute_value => 'RAG_POC_INDEX'
  );
END;
/
```

Ative acesso aos dados com o usuário proprietário:

```sql
BEGIN
  DBMS_CLOUD_AI.ENABLE_DATA_ACCESS();
END;
/
```

## 5. Ativar e testar

```sql
EXEC DBMS_CLOUD_AI.CLEAR_PROFILE;
EXEC DBMS_CLOUD_AI.SET_PROFILE('RAG_POC_PROFILE');

SELECT AI NARRATE
'Qual é o horário de atendimento informado nos documentos?';
```

O teste é aprovado quando a resposta usa o conteúdo real e mostra `Sources` com os objetos do bucket.

## 6. Inspecionar os chunks

```sql
SELECT COUNT(*) AS quantidade_chunks
FROM "RAG_POC_INDEX$VECTAB";
```

O laboratório produziu **14 chunks** para três documentos pequenos.

## Ajustes de qualidade

| Sintoma | Parâmetro a revisar | Efeito provável |
|---|---|---|
| Trecho perde contexto | `chunk_size`, `chunk_overlap` | chunks maiores/mais sobrepostos preservam continuidade |
| Resultados irrelevantes | `similarity_threshold` | limiar maior aumenta precisão e pode reduzir cobertura |
| Contexto insuficiente | `match_limit` | mais resultados ampliam contexto e consumo |
| Português recuperado mal | modelo de embedding | prefira embedding multilíngue |

## Atualização do conteúdo

Depois de alterar objetos no bucket, execute `DBMS_CLOUD_AI.UPDATE_VECTOR_INDEX` conforme a assinatura disponível na versão instalada. Consulte `ALL_ARGUMENTS` antes de automatizar.

Próximo passo: [[NL2SQL-e-Dominios]].
