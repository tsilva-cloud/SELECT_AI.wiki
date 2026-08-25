# Checklist de produção

## Plataforma e ciclo de vida

- [ ] Oracle Home/RU homologado e registrado.
- [ ] Scripts `DBMS_CLOUD*` presentes no Home ativo.
- [ ] Procedimento `catcon.pl` incorporado ao runbook pós-RU quando aplicável.
- [ ] Packages e bodies `VALID` em todas as PDBs alvo.
- [ ] Rollback operacional e janela de mudança definidos.

## Identidade e segredos

- [ ] Usuário de serviço dedicado; aplicação não usa `SYS`.
- [ ] Privilégios mínimos sobre packages e dados.
- [ ] Credencial OCI separada por ambiente.
- [ ] Chaves rotacionadas e nunca armazenadas em Git.
- [ ] Compartments e policies limitados aos recursos necessários.
- [ ] Nenhum `INHERIT PRIVILEGES ON USER SYS` concedido.

## Rede e TLS

- [ ] Egress liberado somente para endpoints necessários.
- [ ] ACEs por principal e porta 443 revisadas.
- [ ] SSL wallet correto e certificados monitorados.
- [ ] DNS, rota e firewall testados a partir dos nós do serviço.
- [ ] Regiões dos endpoints documentadas.

## NL2SQL

- [ ] Perfis organizados por domínio de negócio.
- [ ] Views curadas em vez de tabelas sensíveis.
- [ ] Tabelas e colunas com comentários semânticos.
- [ ] `SHOWSQL` usado na homologação.
- [ ] Perguntas ambíguas, joins e filtros de segurança testados.
- [ ] Limites de custo, tempo e volume definidos.

## RAG

- [ ] Fontes aprovadas, versionadas e com proprietário.
- [ ] Política de atualização do índice definida.
- [ ] `chunk_size`, overlap, threshold e match limit avaliados.
- [ ] Embedding multilíngue validado para português.
- [ ] Respostas exibem fontes e são avaliadas contra gabarito.
- [ ] Testes contra prompt injection nos documentos.
- [ ] Conteúdo removido deixa de ser recuperável após atualização.

## Agents

- [ ] Assinaturas das APIs confirmadas na RU instalada.
- [ ] Tools usam allowlist e são somente leitura por padrão.
- [ ] Ações destrutivas exigem aprovação humana.
- [ ] Limites de iteração, timeout e orçamento definidos.
- [ ] Logs registram task, agent, tool, decisão e resultado.
- [ ] Kill switch e desabilitação rápida testados.

## Observabilidade

| Sinal | Medida recomendada |
|---|---|
| Disponibilidade | sucesso por endpoint/provider |
| Desempenho | p50/p95 de geração e recuperação |
| Qualidade NL2SQL | SQL correto, executável e autorizado |
| Qualidade RAG | precisão das fontes e groundedness |
| Custo | tokens, chamadas e volume de embeddings |
| Segurança | acessos negados, tools acionadas e mudanças de perfil |

## Critério de go-live

O serviço só deve avançar quando infraestrutura, segurança, dados e aplicação assinarem o aceite. Um chat que responde corretamente uma pergunta de demonstração não substitui testes de autorização, qualidade, carga, falha e recuperação.

Voltar para [[Início|Home]].
