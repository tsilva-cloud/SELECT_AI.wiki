# NL2SQL e domínios

`SELECT AI` não exige um perfil por tabela. O desenho recomendável é criar perfis por **domínio de negócio**: vendas, suporte, finanças ou logística. Cada perfil publica um conjunto coerente e governado de objetos.

```mermaid
flowchart TD
    Q[Pergunta de negócio] --> P[Perfil VENDAS_AI]
    P --> V1[View de pedidos]
    P --> V2[View de clientes]
    P --> V3[View de produtos]
    V1 --> S[SQL gerado e executado]
    V2 --> S
    V3 --> S
```

## Um perfil para 50 tabelas?

Não necessariamente. Agrupe apenas os objetos que façam sentido juntos. Um perfil amplo demais aumenta ambiguidade, custo de contexto e risco de exposição.

| Estratégia | Quando usar | Recomendação |
|---|---|---|
| Um perfil por tabela | protótipo isolado | evite em escala |
| Um perfil com todas as tabelas | schema pequeno e homogêneo | use com cuidado |
| Um perfil por domínio | ambientes corporativos | preferido |
| Views semânticas por domínio | nomes físicos complexos ou dados sensíveis | melhor opção |

## Preparar os objetos

Use nomes claros, comentários e views curadas:

```sql
COMMENT ON TABLE orders IS 'Pedidos de venda registrados pela empresa';
COMMENT ON COLUMN orders.order_id IS 'Identificador único do pedido';
COMMENT ON COLUMN orders.product IS 'Nome do produto vendido';
COMMENT ON COLUMN orders.category IS 'Categoria comercial do produto';
COMMENT ON COLUMN orders.order_amount IS 'Valor total do pedido em moeda local';
COMMENT ON COLUMN orders.order_date IS 'Data de realização do pedido';
```

Uma view de domínio reduz a superfície exposta:

```sql
CREATE OR REPLACE VIEW vw_sales_orders AS
SELECT order_id,
       product,
       category,
       order_amount,
       order_date
FROM orders;
```

## Criar um perfil de domínio

Atributos aceitos variam por RU. Este exemplo mostra o padrão conceitual; valide os nomes na documentação e no package da versão instalada.

```sql
BEGIN
  DBMS_CLOUD_AI.CREATE_PROFILE(
    profile_name => 'VENDAS_AI',
    attributes   => q'~{
      "provider": "oci",
      "credential_name": "OCI_GENAI_CRED",
      "region": "sa-saopaulo-1",
      "model": "cohere.command-a-03-2025",
      "oci_compartment_id": "<compartment_ocid>",
      "object_list": [
        {"owner": "AI_POC", "name": "VW_SALES_ORDERS"}
      ]
    }~'
  );
END;
/
```

## Formas do SELECT AI

| Ação | Finalidade |
|---|---|
| `SHOWSQL` | gera/exibe o SQL sem executar |
| `RUNSQL` | gera e executa o SQL |
| `NARRATE` | converte o resultado em narrativa |
| `CHAT` | conversa geral, sem exigir NL2SQL |

Exemplos:

```sql
EXEC DBMS_CLOUD_AI.SET_PROFILE('VENDAS_AI');

SELECT AI SHOWSQL
'Quais produtos tiveram pedidos acima de 500?';

SELECT AI RUNSQL
'Quais produtos tiveram pedidos acima de 500?';

SELECT AI NARRATE
'Resuma as vendas por categoria.';
```

> [!TIP]
> Coloque o prompt entre aspas simples. Em SQLcl, um `?` fora do literal pode ser interpretado como bind/substituição e causar `ORA-17041`.

## O que realmente acontece

Para NL2SQL, a LLM recebe metadados autorizados e gera SQL; o banco valida/executa a instrução e pode narrar o resultado. Para vector search/RAG, a pergunta também passa por embedding, recuperação vetorial e geração final. São pipelines relacionados, porém distintos.

## Governança

- Exponha views, não tabelas brutas, quando houver dados sensíveis.
- Conceda `SELECT` somente ao usuário/role que executará o perfil.
- Teste perguntas ambíguas e tentativas de prompt injection.
- Use `SHOWSQL` durante homologação.
- Registre perguntas, SQL produzido, latência e consumo.

Próximo passo: [[Select-AI-Agent]].
