# verificador-de-fontes-e-dados

Skill para verificar a validade de dados, estatísticas e citações em textos de marketing
e conteúdo B2B, garantindo que nenhum dado distorcido ou inventado chegue à publicação.

---

## Como usar

### No Claude Code (CLI)

```bash
# Invocar a skill e colar o texto a verificar
/verificador-de-fontes-e-dados

# Com argumento direto
/verificador-de-fontes-e-dados [cole aqui o texto com as estatísticas]
```

### No Claude.ai (interface web)

Digite `/verificador-de-fontes-e-dados` no chat e cole o texto a ser verificado na mesma mensagem.

### Fluxo típico

1. Invoque a skill e cole o texto completo (blog post, LP, proposta, artigo)
2. A skill extrai automaticamente todos os dados verificáveis do texto
3. Realiza buscas na web para cada dado identificado
4. Entrega um relatório com status por dado: **VERIFICADO**, **DISTORCIDO** ou **NÃO ENCONTRADO**
5. Para cada problema encontrado, oferece dado substituto verificado ou sugestão de reescrita
6. Conclui com resumo executivo indicando se o texto pode ser publicado e quais ajustes são obrigatórios

---

## Quando usar esta skill

- Revisão de blog posts, artigos, LPs ou propostas com estatísticas externas
- Antes de qualquer publicação que cite relatórios de terceiros (HubSpot, Gartner, Salesforce, McKinsey, etc.)
- Quando você suspeita que um dado pode estar errado ou desatualizado
- Ao final de revisões de conteúdo onde dados foram identificados no texto

---

## Processo de verificação

### Passo 1 — Extração dos dados

Lê o texto completo e extrai todos os dados verificáveis:
- Percentuais e estatísticas ("87% dos profissionais...")
- Citações de relatórios ("segundo o HubSpot State of AI...")
- Afirmações quantitativas atribuídas a fontes externas ("estudos mostram que...")
- Dados internos apresentados como fato ("em projetos da AN1...")

Monta uma lista numerada com cada dado antes de iniciar as buscas.

### Passo 2 — Verificação via web search

Para cada dado, realiza buscas específicas:
- Busca pelo nome do relatório + ano + dado específico
- Busca pelo dado em inglês quando a fonte é estrangeira
- Busca pela fonte diretamente (site oficial, press release, página do relatório)
- Realiza no mínimo 2 buscas por dado antes de declarar "não encontrado"

Estratégias por tipo de fonte:
- **Relatórios anuais** (State of X, Annual Report): nome do relatório + ano + palavras-chave do dado
- **Consultorias** (McKinsey, Gartner, Forrester): site oficial + nome do estudo
- **Plataformas** (HubSpot, Salesforce, LinkedIn): blog oficial + seção de research

### Passo 3 — Classificação de cada dado

| Status | Significado |
|---|---|
| **VERIFICADO** | O dado existe na fonte citada com o sentido correto usado no texto |
| **DISTORCIDO** | O dado existe na fonte, mas com sentido diferente do usado no texto |
| **NÃO ENCONTRADO** | O dado não foi localizado após buscas específicas |

### Passo 4 — Sugestão de substituição

Para dados DISTORCIDOS ou NÃO ENCONTRADOS, sempre oferece:
1. **Dado substituto verificado** — dado real da mesma fonte ou fonte equivalente com link direto
2. **Remoção recomendada** — quando não existe dado verificável, indica remoção e sugere reescrita do trecho

---

## Formato do relatório de saída

```
## RELATÓRIO DE VERIFICAÇÃO DE FONTES

Texto analisado: [título ou descrição]
Data da verificação: [data]
Total de dados verificados: X
Status: X verificados | X distorcidos | X não encontrados

---

### DADO 1
Trecho original: "[citação exata do texto]"
Fonte citada: [nome do relatório/fonte]
Status: VERIFICADO / DISTORCIDO / NÃO ENCONTRADO

O que foi encontrado: [descrição do que a busca retornou]
Link da fonte: [URL quando disponível]

Recomendação: [manter / substituir / remover]
Sugestão de substituição: [dado alternativo verificado, se aplicável]

---

## RESUMO EXECUTIVO

Pode publicar sem ajustes: [sim / não / com ressalvas]

Ajustes obrigatórios antes da publicação:
- [lista de dados que precisam ser corrigidos]

Observações:
- [alertas sobre dados internos sem fonte verificável]
- [alertas sobre dados desatualizados mesmo que corretos]
```

---

## Regras de conduta

- Nunca declara um dado como verificado sem ter encontrado a fonte e confirmado o sentido
- Nunca inventa um link ou URL — se não encontrou, declara "não encontrado"
- Dados internos da empresa não são verificáveis externamente; sinaliza como "dado interno — não verificável por busca"
- Quando um dado estiver correto mas desatualizado, classifica como VERIFICADO com nota de atualização disponível
- Nunca sugere remoção de um dado sem oferecer uma alternativa de reescrita do trecho

---

## Fontes frequentemente verificadas (contexto AN1)

- HubSpot (State of AI, State of Marketing, State of Sales)
- Salesforce (State of Sales, State of the Connected Customer)
- Gartner (Magic Quadrant, relatórios setoriais)
- McKinsey (relatórios de transformação digital e IA)
- LinkedIn (relatórios B2B e de marketing)

Prioriza o site oficial da fonte antes de fontes secundárias.
Desconfia de dados muito redondos ou muito precisos sem contexto de metodologia.
