# Oracle AI Database 26ai no Exadata Exascale

> Wiki técnica e executiva sobre habilitação do `DBMS_CLOUD`, `DBMS_CLOUD_AI` e `DBMS_CLOUD_AI_AGENT`, uso de **SELECT AI**, **NL2SQL**, **RAG** e agentes dentro do Oracle Database.

## Visão em 30 segundos

| Camada | Papel no laboratório | Resultado validado |
|---|---|---|
| Exadata Database Service on Exascale | Banco gerenciado e conectividade de saída | PDB aberta em `READ WRITE` |
| Oracle AI Database 26ai | Runtime SQL, JSON e vetores | Release técnica `23.26.3.0.0` |
| `DBMS_CLOUD` | Credenciais e acesso HTTPS a serviços OCI | Object Storage listado pelo banco |
| `DBMS_CLOUD_AI` | Perfis de IA, SELECT AI e índice vetorial | NL2SQL e RAG funcionando |
| `DBMS_CLOUD_AI_AGENT` | Orquestração de agentes, tarefas, ferramentas e times | APIs presentes no package |
| OCI Generative AI | Chat e embeddings | Região São Paulo |
| OCI Object Storage | Documentos-fonte do RAG | Região Montréal |

```mermaid
flowchart LR
    U[Usuário ou aplicação] --> SQL[SELECT AI]
    SQL --> DB[Oracle AI Database 26ai]
    DB --> IDX[Índice vetorial local]
    DB --> GEN[OCI Generative AI<br/>São Paulo]
    IDX --> OBJ[Object Storage<br/>Montréal]
```

## O que foi comprovado

- Instalação da família `DBMS_CLOUD` com `catcon.pl`.
- Diferença entre o nome comercial **26ai** e a numeração de release `23.26.x`.
- Presença dos scripts do Agent no Oracle Home `23.26.3`, enquanto o Home `23.26.0` observado no laboratório não os continha.
- Acesso autenticado ao Object Storage a partir da PDB.
- Criação de índice RAG sobre três arquivos `.txt`, resultando em 14 chunks.
- Resposta `SELECT AI NARRATE` fundamentada nos documentos, com links das fontes.
- Uso de perfis por domínio para evitar criar um perfil por tabela.

> [!IMPORTANT]
> As versões e scripts observados são evidência deste laboratório. Antes de reproduzir em outro ambiente, confirme o conteúdo do Oracle Home e a documentação da RU instalada.

## Navegação sugerida

1. [[Compatibilidade-e-Instalacao]]
2. [[Arquitetura-e-Seguranca]]
3. [[Laboratorio-RAG]]
4. [[NL2SQL-e-Dominios]]
5. [[Select-AI-Agent]]
6. [[Troubleshooting]]
7. [[Checklist-de-Producao]]

## Artefato visual

O desenho editável está em [`assets/oracle-select-ai-architecture.excalidraw`](assets/oracle-select-ai-architecture.excalidraw). Importe-o em [Excalidraw](https://excalidraw.com/) para apresentar ou adaptar ao cliente.

---

Ambiente de referência: Oracle AI Database 26ai EE Extreme Performance, versão `23.26.3.0.0`, PDB dedicada ao laboratório.
