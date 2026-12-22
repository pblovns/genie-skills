# Guia: Skills no Genie One

**E quando usar Genie One, Genie Agent ou Genie Code**

> **Levantamento em 18/12/2026.** Baseado na documentação oficial da Databricks (páginas atualizadas entre 09/11 e 17/12/2026), no padrão aberto Agent Skills e em artigos de comunidade e de terceiros, sempre sinalizados.
>
> Os marcadores **[R1] a [R18]** remetem à seção [13. Referências](#13-referências), com título, tipo de fonte, data e URL.
>
> Recursos em **Beta** ou **Public Preview** podem mudar. Trechos marcados como *síntese* ou *recomendação* são conclusões deste guia, não afirmações das fontes.

## Sumário

1. [Resumo executivo](#1-resumo-executivo)
2. [Onde cada tipo de conhecimento deve ficar](#2-onde-cada-tipo-de-conhecimento-deve-ficar)
3. [Onde a skill mora e quem enxerga](#3-onde-a-skill-mora-e-quem-enxerga)
4. [Como configurar](#4-como-configurar)
5. [Anatomia de uma skill](#5-anatomia-de-uma-skill)
6. [Como escrever uma boa skill](#6-como-escrever-uma-boa-skill)
7. [Anti-padrões e checklist](#7-anti-padrões-e-checklist)
8. [A skill não dispara: o que verificar](#8-a-skill-não-dispara-o-que-verificar)
9. [Quando usar Genie One, Genie Agent ou Genie Code](#9-quando-usar-genie-one-genie-agent-ou-genie-code)
10. [Produção, governança e CI/CD](#10-produção-governança-e-cicd)
11. [Linha do tempo](#11-linha-do-tempo)
12. [Status, renomeações e lacunas](#12-status-renomeações-e-lacunas)
13. [Referências](#13-referências)
14. [Apêndice A: prompts prontos](#apêndice-a-prompts-prontos)

---

## 1. Resumo executivo

1. **O que é.** Uma skill é uma pasta com `SKILL.md` (frontmatter com `name` e `description`, mais instruções em Markdown) e, opcionalmente, `scripts/`, `references/` e `assets/`, no formato aberto Agent Skills [R14].
2. **Como o Genie One a usa.** Ele lê só nome e descrição até concluir que a skill é relevante; depois carrega o corpo e, por fim, apenas os arquivos de apoio que um passo exigir [R11][R14]. Também dá para chamá-la com `/nome` [R1].
3. **Onde fica.** Genie One e Genie Code leem as mesmas pastas `.assistant/skills/`: usuário, workspace e pastas extras registradas no Genie Code [R1][R2].
4. **Limites no Genie One.** Até 3 níveis de pasta, 50 itens por skill, somente texto e 100 skills ativas [R1].
5. **Compartilhar e governar.** Publicar no Unity Catalog (Unity Gateway Skills) está em **Beta**, e existe uma GitHub Action oficial para CI/CD [R1][R6][R7].
6. **O que a skill guarda.** O *método*: passos, checagens e formato. Definições de negócio ficam na Ontology, o conhecimento de um domínio de dados no Genie Agent e as convenções de toda conversa nas instructions [R11].
7. **Quando usar o quê.** Genie One para perguntar e consumir, Genie Agent para encapsular o contexto de um domínio, Genie Code para construir e alterar [R13][R17].
8. **Principal ressalva.** A documentação oficial só trata skills no chat do Genie One e no Genie Code, e um teste de comunidade viu o Genie Agent ignorar a skill [R1][R16].

---

## 2. Onde cada tipo de conhecimento deve ficar

Uma skill é uma receita de trabalho que o Genie One segue sob demanda, com formato e checagens consistentes a cada execução [R11]. Ele a usa quando você a chama ou quando julga que ela é relevante para o pedido, então dá para acumular skills sem que a orientação de uma vaze para outras tarefas [R11].

| O que você quer ensinar | Onde colocar | Fonte |
|---|---|---|
| O que um termo significa (ex.: "cliente ativo", "margem bruta") | Ontology (metric views, Pages e Domains) | [R11] |
| Como executar uma tarefa: passos, checagens e formato de saída | **Skill** | [R11] |
| Tabelas, joins e regras de negócio de um domínio (vendas, finanças, RH) | Genie Agent | [R11][R8] |
| Convenções que valem para toda conversa no Genie One | Workspace instructions do Genie One | [R11] |
| Fatos pessoais (cargo, moeda de relatório) | Memory do Genie One | [R11][R3] |
| Convenções de código para todo uso do Genie Code | Instruções do Genie Code (usuário ou workspace) e AGENTS.md / CLAUDE.md | [R4] |

A camada de ontologia agora se chama **Unity Ontology** (renomeada em 17/12/2026; antes, Genie Ontology) [R9]. Fontes anteriores a essa data usam o nome antigo.

### Skill × instruções no Genie Code

- As instruções (usuário: `.assistant_instructions.md`; workspace: `.assistant_workspace_instructions.md`) valem para toda resposta, exceto Quick Fix e Autocomplete, e têm limite de 20.000 caracteres [R4].
- Skills carregam só quando o pedido e a descrição indicam relevância, ou quando chamadas com `@`, e podem trazer scripts, exemplos e recursos [R2].

### Quando vale criar uma skill

Vale criar quando você explica a mesma coisa ao Genie One mais de uma vez: tarefas recorrentes com etapas, formato que importa, regras fixas ou o mesmo ajuste manual a cada resposta [R11].

---

## 3. Onde a skill mora e quem enxerga

**Usuário**

- Local: `/Workspace/Users/{email}/.assistant/skills/` [R1].
- Visível só para você até ser compartilhada. Pode ser editada no Genie One [R1].

**Workspace**

- Local: `/Workspace/.assistant/skills/`, criada por admin e liberada para usuários e grupos por ACL de pasta (da pasta toda ou de skills individuais) [R1][R2].
- O Genie One lê com as suas permissões: só aparecem skills em pastas onde você tem CAN VIEW ou mais, e as sem acesso somem sem mensagem de erro [R1].
- Não dá para editar nem desligar no Genie One [R1].

**Pastas extras (registradas no Genie Code)**

- Skills de outras pastas do workspace registradas no Genie Code (por exemplo, uma Databricks Git folder) também aparecem no Genie One, ligadas por padrão [R1][R2].
- Dá para desligá-las, mas não editá-las. Adicionar ou remover pastas é nas configurações do Genie Code [R1].
- O registro vale só para quem registrou, não para o workspace inteiro [R2].

**Unity Catalog (Unity Gateway Skills, Beta)**

- A skill vira um objeto `catalog.schema.skill`, governado pelos mesmos privilégios e pela mesma auditoria dos outros dados [R5][R7].
- Quem recebe acesso instala ou desinstala a skill para usá-la nos próprios chats [R1].
- Arquivos novos em skill publicada entram pelo Catalog Explorer, não pela UI do Genie One [R1].

**My Skills (Beta)**

- Skills privadas no seu próprio local do UC (Catalog Explorer > My Data), sem catálogo, schema ou permissões a configurar [R9][R6].
- Não podem ser compartilhadas [R6].

**Skills de indústria (Genie for Industries)**

- A Databricks entrega skills específicas de indústria nos context engines. Ao experimentar um context engine, a skill dele no Genie One é ligada para você [R1]. O Genie for Industries ficou GA em 10/12/2026 [R9].

**Limite.** Até 100 skills disponíveis no chat. A contagem segue esta ordem: skills de workspace, suas, de outras pastas e compartilhadas instaladas do UC. Para usar uma além do teto, desligue outra [R1].

---

## 4. Como configurar

### 4.1 Criar pelo chat do Genie One

- Peça em linguagem natural (ex.: "Crie uma skill que resuma as tendências semanais de vendas da minha região"). O Genie One cria e salva em `/Workspace/Users/{email}/.assistant/skills/` [R1].
- Para skills mais ricas, descreva o fluxo e peça que ele **te entreviste antes de escrever** (veja o [Apêndice A](#apêndice-a-prompts-prontos)) [R11].

### 4.2 Upload de skills (Public Preview)

1. No menu lateral, abra **Customizations** > **Skills**.
2. Clique em **+ New** > **Upload Skills**.
3. Envie um ou mais `SKILL.md`, uma pasta com uma skill e seus arquivos de apoio, ou uma pasta com várias skills (por exemplo, a pasta de skills inteira).
4. A skill precisa seguir a especificação Agent Skills e é salva em `/Workspace/Users/{email}/.assistant/skills/`. Se já existir uma com o mesmo nome, o Genie One pede confirmação antes de substituir.

Fonte: [R1].

### 4.3 Criar manualmente (arquivos)

- Caminhos: workspace em `Workspace/.assistant/skills/`; usuário em `/Users/{username}/.assistant/skills/` [R2].
- Cada skill tem a própria pasta e um `SKILL.md` obrigatório, com frontmatter (`name`, `description`) [R2].
- O corpo deve trazer instruções passo a passo, exemplos de entrada e saída e casos de borda [R2].
- Arquivos adicionais (docs, templates, scripts) são citados por caminho relativo à raiz da skill [R2].

```text
Workspace/.assistant/skills/
└── qualidade-de-dados/
    ├── SKILL.md              # visão geral e passos
    ├── regras.md             # regras de qualidade por domínio
    └── scripts/
        └── validar_tabela.py # verificação repetível
```

*(Estrutura de exemplo criada para este guia.)*

### 4.4 No Genie Code

- Em **Customizations** > **Skills** > **New**: *Create with Genie*, *Upload from computer* (arraste as pastas ou use *Browse folders*; cada pasta precisa ter `SKILL.md`) ou *Add from workspace folder* [R2].
- Admins veem duas seções: **For everyone in this workspace** (skills de workspace, em `/Workspace/.assistant/skills/`) e **Just for me** (skills pessoais, em `/Users/{username}/.assistant/skills/`) [R2].
- **Atenção:** subir uma skill de workspace com o nome de uma existente a substitui para todo o workspace [R2].
- O Genie Code já traz skills embutidas para fluxos comuns: código em notebooks, exploração de dados no UC, dashboards, pipelines e MLflow [R2].

### 4.5 Invocar

- **Automático:** a skill é carregada quando o pedido e a descrição combinam [R1][R2].
- **Manual:** `/nome-da-skill` no Genie One; `@nome-da-skill` no Genie Code [R1][R2].

### 4.6 Editar, atualizar e remover

- **Pelo chat:** peça a mudança e revise o que mudou na barra lateral [R1].
- **Pela página da skill:** **Customizations** > **Skills** > (skill), menu ao lado de **Share**: *Edit with Genie*, *Open in workspace editor* ou *Remove skill* [R1].
- **Depois de editar, abra um chat novo.** A mudança não vale em conversa já aberta. Se a skill parecer desatualizada, faça hard refresh da aba [R2][R16].
- Skills de workspace e de pastas extras não são editáveis no Genie One; as de pastas extras podem ser desligadas [R1].
- *Observação de comunidade, ausente da doc oficial:* a autora de [R16] relata um interruptor para ligar e desligar cada skill e uma opção para salvar uma resposta como skill. Confirme no seu workspace.

### 4.7 Compartilhar com o time (Beta)

**Pré-requisitos** [R1][R7]

- Um admin do workspace liga **Unity Gateway Skills** na página Previews do workspace, ou um admin da conta liga **Enhanced Unity Gateway** na página Previews da conta. Workspaces com Compliance Security Profile precisam ligar **Unity Gateway Skills** no próprio workspace.
- Um admin do workspace liga também **Unity Gateway skills in Genie**.

**Privilégios (resumo; tabela completa na [seção 10.2](#102-privilégios))** [R1]

- Publicar: USE CATALOG, USE SCHEMA e CREATE VOLUME no schema de destino.
- Instalar e usar: USE CATALOG, USE SCHEMA e READ VOLUME.

**Passos** [R1]

1. **Customizations** > **Skills** > selecione a skill > **Share**.
2. Em **Publish to**, escolha catálogo e schema.
3. Adicione usuários, grupos ou service principals e defina o nível de acesso geral.
4. Clique em **Done**.

Quem publica vira dono da skill, e ela continua privada até você conceder acesso [R6].

### 4.8 Encontrar e instalar skills compartilhadas

- Skills compartilhadas com você aparecem ao lado das suas na página de customização, com opção de instalar e desinstalar [R1].
- Pelo chat: **+** no campo de mensagem > **Skills** > **Browse skills** [R1].

### 4.9 Tarefas agendadas

- Skills instaladas valem em scheduled tasks, inclusive nas compartilhadas com o time [R1].
- O resultado chega no chat e por e-mail [R11].
- Se a skill normalmente pausa para você revisar, diga o que ela deve fazer numa execução agendada, quando ninguém estará lá para responder [R11].

### 4.10 Distribuir para o time: quatro caminhos

| Caminho | Alcance | Como | Atenção |
|---|---|---|---|
| Upload da pasta inteira | Cada pessoa que fizer | Genie One: *Upload Skills* com a pasta de skills. Genie Code: *Upload from computer* | Nome repetido substitui a skill existente [R1][R2] |
| Skills de workspace | Todo o workspace | Admin sobe em *For everyone in this workspace* ou grava em `/Workspace/.assistant/skills/` | Somente leitura no Genie One; mesmo nome substitui para todos [R1][R2] |
| Git folder + pasta extra | Quem registrar | Clone o repositório como Databricks Git folder e use *Add from workspace folder* apontando para a pasta-pai das skills | Dá versionamento e rollback. Registre a pasta-pai, nunca uma pasta com `SKILL.md` na raiz [R2] |
| Unity Catalog (Beta) | Quem receber READ VOLUME | Publicar pelo *Share* do Genie One, pela CLI ou por GitHub Action | Governança, auditoria e nenhuma cópia para sincronizar [R6][R7] |

---

## 5. Anatomia de uma skill

### 5.1 Frontmatter do `SKILL.md`

| Campo | Obrigatório | Regras |
|---|---|---|
| `name` | Sim | 1 a 64 caracteres; letras minúsculas, números e hífens; sem hífen no início ou no fim e sem hífens seguidos; igual ao nome da pasta [R14] |
| `description` | Sim | 1 a 1024 caracteres; diz o que a skill faz **e quando usar**; inclua palavras-chave que o usuário realmente usaria [R14] |
| `license` | Não | Nome da licença ou arquivo de licença incluído [R14] |
| `compatibility` | Não | Até 500 caracteres; requisitos de ambiente, só se existirem [R14] |
| `metadata` | Não | Mapa de texto para texto (autor, versão etc.); prefira chaves pouco comuns para evitar conflito [R14] |
| `allowed-tools` | Não (experimental) | Ferramentas pré-aprovadas, separadas por espaço; o suporte varia por implementação [R14] |

Se a mesma skill também for usada em produtos da Anthropic, valem regras extras: `name` e `description` não podem ter tags XML, e `name` não pode conter as palavras reservadas `anthropic` e `claude` [R15].

### 5.2 Template ilustrativo

*Exemplo criado para este guia; não vem de nenhuma fonte.*

```markdown
---
name: fechamento-mensal-vendas
description: Monta o resumo mensal de vendas por canal, destaca variações atípicas e lista riscos para a liderança. Use quando o usuário pedir "fechamento do mês", "resumo mensal de vendas" ou "relatório de canais".
metadata:
  owner: time-de-dados
  version: "1.0"
---

# Fechamento mensal de vendas

## Quando usar
- Pedidos de resumo mensal por canal ou de fechamento de vendas.
- Não usar para análise ad hoc de um único produto.

## Passos
1. Confirmar qual é o último mês com dados completos.
2. Puxar as medidas obrigatórias (ver `references/medidas.md`).
3. Aplicar os limiares de atipicidade das regras fixas.
4. Aprofundar cada item atípico até conseguir explicá-lo em uma frase.
5. Redigir no formato de `references/exemplo-referencia.md`.

## Regras fixas
- Arredondar valores monetários para milhares.
- Incluir sempre a seção "Lista de observação", mesmo que vazia.
- Se o mês estiver incompleto, avisar e usar o último mês completo.

## Formato de saída
Manchete (1 linha), tabela por canal, destaques, riscos e lista de observação.

## Casos de borda
- Canal novo sem histórico: reportar como "sem base de comparação".
```

### 5.3 Pastas e arquivos que ajudam

| Item | Para quê | Dicas |
|---|---|---|
| `SKILL.md` | Instruções principais: visão geral, passos, defaults e links para o resto | Menos de 500 linhas e cerca de 5.000 tokens [R14] |
| `scripts/` | Código executável para tarefas determinísticas | Autocontido ou com dependências documentadas, mensagens de erro úteis e tratamento de casos de borda [R14]. Deixe claro se o agente deve **executar** ou só **ler** o script [R15] |
| `references/` | Documentação carregada sob demanda (regras por domínio, esquemas, guias longos) | Arquivos pequenos e focados [R14]; sumário nos que passam de 100 linhas [R15] |
| `assets/` | Templates, esquemas e tabelas de consulta | No Genie One, somente texto: sem imagem, PDF ou binário [R1][R14] |
| Exemplo de referência | Saída aprovada, guardada na skill como alvo | Peça ao Genie One para salvar quando o resultado ficar como você quer [R11] |

### 5.4 Limites do Genie One [R1]

- Até 3 níveis de pasta e 50 arquivos ou pastas por skill.
- Somente arquivos de texto (sem imagens, PDFs ou binários).
- Até 100 skills ativas no chat.
- Em skill publicada no UC, arquivos novos entram só pelo Catalog Explorer.

### 5.5 Carregamento progressivo [R14]

1. **Metadados (cerca de 100 tokens):** `name` e `description` de todas as skills entram no contexto no início.
2. **Instruções (recomendado abaixo de 5.000 tokens):** o corpo do `SKILL.md` carrega quando a skill é ativada.
3. **Recursos:** `scripts/`, `references/` e `assets/` carregam só quando necessários.

Mantenha o `SKILL.md` abaixo de 500 linhas e mova o detalhe para arquivos separados [R14]. Isso importa porque o contexto é compartilhado com o histórico da conversa, o prompt de sistema e os metadados das outras skills [R15].

### 5.6 Referências entre arquivos

- Use caminhos relativos à raiz da skill e barras normais (`/`), nunca barra invertida [R14][R15].
- Mantenha as referências a um nível de profundidade a partir do `SKILL.md`: cadeias A, B, C fazem o modelo ler só parte do arquivo [R14][R15].
- Dê nomes descritivos (`regras-de-validacao.md`, não `doc2.md`) e organize por domínio [R15].
- Arquivos de referência com mais de 100 linhas ganham sumário no topo [R15].
- *Síntese:* o limite de 3 níveis de pasta é da plataforma [R1]; a recomendação de um nível trata da cadeia de links entre arquivos [R14][R15]. Os dois convivem.

### 5.7 Scripts

- No Genie Code, skills podem incluir scripts executáveis [R2].
- Para o Genie One, a doc oficial diz apenas que a skill pode ter vários arquivos e subpastas de texto, sem detalhar como scripts são executados [R1]. Um artigo de comunidade mostra a skill acionando scripts de uma pasta `scripts/` [R16]. Teste antes de depender disso.
- Boas práticas gerais: o script resolve o problema em vez de empurrar o erro para o modelo, documenta constantes e lista as dependências [R15].

### 5.8 Validação local

A spec traz uma biblioteca de referência com o comando `skills-ref validate ./minha-skill`, que checa frontmatter e convenções de nome [R14].

---

## 6. Como escrever uma boa skill

### 6.1 Mapeie o fluxo antes de escrever

Descreva o trabalho de ponta a ponta e responda: quando usar (o que alguém pediria); que dados, Genie Agents, documentos ou conectores entram; em que ordem e com que dependências; onde é preciso aprofundar até explicar um resultado; o que se checa sempre (números e condições do resultado); como é a saída (formato, tamanho, tom, destino); e onde você quer opinar (ir direto ao fim, pausar para revisão ou perguntar antes) [R11].

Dica: descreva o fluxo com as suas palavras e peça ao Genie One que te entreviste antes de escrever [R11] (prompt no [Apêndice A](#apêndice-a-prompts-prontos)).

### 6.2 Rigidez × julgamento [R11][R15]

- Seja rígido no que outras pessoas ou sistemas consomem: números comparados ao longo do tempo, formato esperado por outro time ou sistema, limiares, disclaimers e assinaturas. Diga também o que fazer quando algo faltar (por exemplo, manter a seção sempre presente, mesmo vazia) [R11].
- Deixe espaço para julgamento onde o contexto decide: priorização, ênfase e explicação [R11].
- Calibre o grau de liberdade ao risco: alto (heurísticas em texto), médio (pseudocódigo ou script com parâmetros) ou baixo (script exato, sem variações) para operações frágeis [R15].

### 6.3 Skills pequenas e encadeadas [R11]

- Comece com uma skill e divida quando as instruções cobrirem dois trabalhos ou quando você copiar as mesmas regras para outra skill.
- Três papéis comuns: uma skill que faz a tarefa, uma com o know-how compartilhado e uma que orquestra as outras.

### 6.4 Nome e description [R14][R15][R6][R16]

- A `description` é o que o agente compara com o pedido; é o campo mais importante [R6][R16].
- Escreva em terceira pessoa ("Gera relatório...", não "Eu posso..." nem "Você pode...") [R15].
- Diga o que a skill faz, quando usar e inclua termos e frases-gatilho que o usuário usaria [R14][R15][R16].
- Use nomes claros e consistentes na coleção (verbo no gerúndio ou substantivo descritivo) e evite `helper`, `utils` e `tools` [R15].

### 6.5 Conteúdo [R15][R2]

- Seja conciso: parta do princípio de que o modelo já é competente e de que cada parágrafo custa contexto [R15].
- Traga exemplos concretos de entrada e saída, passos explícitos e casos de borda [R2][R15].
- Dê um default claro em vez de várias opções; cite a alternativa só para casos específicos [R15].
- Em fluxos longos, use checklists; em tarefas críticas, laços de validação (validar, corrigir, repetir) [R15].
- Separe orientação (Markdown) de automação (scripts) [R2].
- Se citar ferramentas MCP, a Anthropic recomenda o nome qualificado (servidor:ferramenta) [R15]. Isso não foi verificado para o Genie One.

### 6.6 Testar [R15][R11][R3][R9]

- Escreva avaliações antes da documentação: pelo menos 3 cenários, com um baseline sem a skill [R15].
- Peça como o usuário pediria, sem citar a skill pelo nome [R11].
- Corrija na conversa. Quando a saída ficar certa, salve-a como exemplo de referência e reteste em um chat novo [R11].
- Teste com os modelos que o time usa. Nos chats de workspace do Genie One dá para escolher modelo e esforço de raciocínio [R15][R3][R9].
- Leia o que o Genie One escreveu: cada linha vira instrução [R11].

### 6.7 Iterar e versionar [R2][R15]

- Use o próprio Genie para redigir e ajustar a skill, observe onde o agente tropeça (passos esquecidos, arquivos ignorados) e atualize [R2][R15].
- Versione em Git (Git folders) e registre a pasta como fonte de skills [R2].

---

## 7. Anti-padrões e checklist

### 7.1 Escopo e conteúdo

- **Skill "faz-tudo".** Divida quando cobrir dois trabalhos ou quando copiar regras para outra skill [R11].
- **Explicar o que o modelo já sabe, ou contexto demais.** Gasta contexto e dilui o que importa [R2][R15].
- **Tudo em aberto.** O que outros consomem (números comparados no tempo, formato, limiares, disclaimers) precisa ser rígido, com regra para dado faltando [R11].
- **Várias opções sem default.** Escolha uma abordagem padrão e cite a alternativa só para casos específicos [R15].
- **Informação com data.** Evite "antes de ago/2025 use X": mantenha o método atual no corpo e o legado numa seção separada [R15].
- **Terminologia inconsistente.** Escolha um termo por conceito e mantenha-o [R15].
- **Misturar orientação e automação.** Markdown para a intenção, scripts para ações repetíveis [R2].

### 7.2 Nome e description

- **Description vaga**, como "ajuda com documentos" [R15].
- **Description em primeira ou segunda pessoa** [R15].
- **Description sem "quando usar" e sem gatilhos** [R14][R16].
- **Nomes genéricos** (`helper`, `utils`, `tools`) ou com palavras reservadas, se a skill também rodar em produtos da Anthropic [R15].
- **Nome da pasta diferente de `name`.** A spec exige que sejam iguais [R14], e na GitHub Action o nome da pasta vira o identificador no UC [R6]. O artigo de comunidade [R16] diz que não precisam coincidir; não conte com isso.

### 7.3 Estrutura e arquivos

- **Referências em cadeia** (A, B, C) [R15].
- **Caminhos com barra invertida** [R15].
- **Arquivos longos sem sumário, ou com nomes pouco descritivos** [R15].
- **Binários (imagem, PDF), mais de 3 níveis de pasta ou mais de 50 itens** no Genie One [R1].
- **Registrar como pasta extra uma pasta que tem `SKILL.md` na raiz.** Registre a pasta-pai [R2].

### 7.4 Teste e ciclo de vida

- **Testar chamando a skill pelo nome** em vez de pedir como o usuário pede [R11].
- **Validar só na conversa em que você corrigiu.** Reteste em chat novo [R11].
- **Não ler o que o Genie One escreveu** [R11].
- **Esperar que a edição valha num chat aberto** [R2][R16].
- **Concluir que a skill não funciona sem checar se está ligada** [R16].
- **Não versionar** [R2].
- **Pausar para revisão numa tarefa agendada sem dizer o que fazer** [R11].

### 7.5 Plataforma e governança

- **Esperar skill dentro de um Genie Agent** [R1][R16].
- **Tentar editar ou desligar skill de workspace no Genie One** [R1].
- **Subir skill de workspace com nome já existente**: ela substitui a anterior para todos [R2].
- **Passar de 100 skills ativas** [R1].
- **Subir arquivos em skill publicada pela UI do Genie One.** Use o Catalog Explorer [R1].
- **Conceder só WRITE VOLUME.** É preciso READ VOLUME junto [R7].
- **Apagar a pasta no repositório esperando apagar a skill no UC** [R6].
- **Tentar apagar skill que está num share.** Remova-a dos shares antes [R7].
- **Usar a GitHub Action em `@main` sem fixar versão** [R6].
- **Credenciais ou dados sensíveis no `SKILL.md`.** *Recomendação deste guia:* o conteúdo é lido pelo modelo e fica visível a quem tem acesso à skill.

### 7.6 Conhecimento no lugar errado

Veja a tabela da [seção 2](#2-onde-cada-tipo-de-conhecimento-deve-ficar). Definições de negócio, convenções globais e fatos pessoais não pertencem à skill [R11]. No Genie Code, as instruções têm limite de 20.000 caracteres [R4]; o que for específico de uma tarefa deve virar skill (*síntese* de [R2] e [R4]).

### 7.7 Checklist pré-publicação

- [ ] `name` com até 64 caracteres, minúsculas e hífens, igual ao nome da pasta [R14]
- [ ] `description` com até 1024 caracteres, em terceira pessoa, dizendo o que faz, quando usar e com termos-gatilho [R14][R15]
- [ ] `SKILL.md` com menos de 500 linhas (cerca de 5.000 tokens) [R14]
- [ ] Referências a um nível de profundidade; arquivos com mais de 100 linhas têm sumário [R14][R15]
- [ ] Só texto, até 3 níveis de pasta e 50 itens [R1]
- [ ] Um default claro em vez de várias opções; sem datas que envelhecem [R15]
- [ ] Terminologia consistente [R15]
- [ ] Partes rígidas definidas (números, formato, limiares, disclaimers) e regra para dado faltando [R11]
- [ ] Exemplo de referência salvo na skill [R11]
- [ ] Testada com pedidos em linguagem natural, em chat novo [R11]
- [ ] Comportamento definido para execução agendada, se a skill pausa para revisão [R11]
- [ ] Sem credenciais ou dados sensíveis (*recomendação*)
- [ ] Versionada em Git e, se for compartilhada, publicada por CI/CD [R2][R6]
- [ ] Permissões concedidas (READ VOLUME e demais) a quem vai usar [R7]

---

## 8. A skill não dispara: o que verificar

| Sintoma | O que verificar |
|---|---|
| A skill nunca dispara | Está ligada? [R16] A `description` cobre as palavras que o usuário usa? [R15][R16] Se é de workspace, você tem CAN VIEW? [R1] Passou do teto de 100? [R1] Você está num Genie Agent em vez do chat do Genie One? [R16] Se é compartilhada, foi instalada? [R1] |
| A mudança não aparece | Abra um chat novo e, se preciso, faça hard refresh da aba [R2] |
| Skill de pasta extra não aparece | Você registrou a pasta-pai (e não a pasta de uma skill)? Cada skill está numa subpasta com `SKILL.md`? Você tem acesso de leitura? [R2] |
| Não consigo compartilhar | Os previews estão ligados e os privilégios corretos? [R1][R7] Workspace com Compliance Security Profile precisa ligar Unity Gateway Skills no próprio workspace [R7] |
| Não consigo anexar arquivo à skill publicada | Use o Catalog Explorer [R1] |
| Falha ao publicar no UC | O schema está em catálogo padrão com managed storage? [R7] Os privilégios estão corretos? [R6][R7] |
| A GitHub Action falha | Environment `production` restrito à branch de publicação; federação OIDC com o subject exato; variáveis `DATABRICKS_HOST` e `DATABRICKS_CLIENT_ID`; runner com rota até o workspace. O `dry-run` não testa autenticação, rede nem permissões [R6] |

---

## 9. Quando usar Genie One, Genie Agent ou Genie Code

### 9.1 Em uma linha

| Se você quer... | Use | Fonte |
|---|---|---|
| Fazer perguntas e consumir dados, dashboards, apps e documentos em linguagem natural | **Genie One** | [R13] |
| Dar a um domínio dados confiáveis, métricas e regras de negócio para respostas repetíveis | **Genie Agent** | [R8][R17] |
| Construir ou alterar algo: código, pipelines, dashboards, depuração | **Genie Code** | [R13] |
| Ensinar um passo a passo repetível (método, checagens, formato) | **Skill** (Genie One ou Genie Code) | [R11][R2] |

### 9.2 Genie One

- **Para quem:** usuários de negócio [R13].
- **O que é:** interface simplificada e ponto de entrada único para dados e IA, sem lidar com compute, queries, modelos ou notebooks. Pode operar no nível do workspace ou da conta [R13].
- **Onde:** home do Genie One (adicione `/one` à URL do workspace), apps iOS e Android, Slack, Microsoft Teams, Excel, Google Sheets e app macOS [R13][R18].
- **Faz:** responder perguntas, abrir dashboards, usar Databricks Apps, rodar tarefas agendadas, produzir documentos e agir em ferramentas conectadas por MCP [R3][R13].
- **Como responde:** procura um Genie Agent relevante; sem match, busca dashboards, queries e metric views [R3][R13].
- **Customização:** skills, workspace instructions do Genie One, memory e conectores MCP [R1][R3][R11].
- **Requisitos:** CAN USE em pelo menos um SQL warehouse; acesso Consumer basta para o chat [R3][R13].

### 9.3 Genie Agent (antigo Genie Space)

- **Para quem:** analistas configuram; usuários de negócio consultam pelo chat [R8].
- **O que é:** ambiente por domínio, com dados confiáveis do UC, SQL de exemplo, instruções e trusted assets [R8][R13].
- **Onde:** dentro do Genie One, em dashboards, em iframe ou via API [R18].
- **Quando criar:** quando a mesma pergunta de negócio se repete e a resposta depende de contexto que não está nas tabelas. Se o Genie One já responde de forma confiável, não precisa de Agent [R17] (fonte de terceiros). Também dá para transformar uma conversa do Genie One em Agent reaproveitável [R13][R3].
- **Requisitos:** warehouse pro ou serverless; criar exige o entitlement Databricks SQL (só Consumer não cria) [R8].
- **Novo (Beta, 02/12/2026):** um Agent pode usar outros Agents como subagents [R9].
- **Atenção:** muitos Agents no workspace podem reduzir a precisão do roteamento do chat [R3].
- **Skills:** não documentado; um teste de comunidade viu o Agent ignorar a skill [R16].

### 9.4 Genie Code

- **Para quem:** devs e profissionais técnicos [R13].
- **O que é:** assistente de código e dados agentic dentro do workspace [R13].
- **Onde:** notebooks, editor SQL, editor de pipelines, dashboards AI/BI, MLflow, jobs e Lakeflow [R13][R18].
- **Faz:** gerar e rodar código, construir pipelines e dashboards, depurar, explicar e otimizar código [R13]. Também constrói Genie Agents, e os context engines de indústria trazem uma skill-construtora da Databricks para isso [R8][R2].
- **Como trabalha:** planeja, recupera contexto, roda código, usa a saída e corrige erros. Por padrão, um classificador aprova as ações de ferramenta que cumprem o pedido e bloqueia as que passam dele; dá para trocar para aprovação manual [R13]. Perto de produção, mantenha a aprovação manual (recomendação de [R17]).
- **Customização:** skills (workspace, usuário e pastas extras), instruções (usuário e workspace), AGENTS.md / CLAUDE.md, MCP e memory [R2][R4][R13].
- **Requisitos:** as capacidades agentic exigem partner-powered AI features e região suportada [R13]. Sem partner-powered AI, o Genie Code passou a usar um modelo hospedado pela Databricks nessas capacidades, com rollout gradual desde 02/12/2026 [R9].

### 9.5 Fluxo de decisão (*síntese* de [R3], [R8], [R11], [R13] e [R17])

1. Quer saber algo sobre dados? Comece pelo **Genie One**.
2. A resposta saiu confiável? Então não precisa de Agent. Se faltou contexto de domínio (definições, tabelas, joins, SQL de exemplo), crie ou ajuste um **Genie Agent**.
3. A qualidade depende de um processo que você repete (passos, checagens, formato)? Crie uma **skill** no Genie One.
4. Precisa construir ou alterar algo, ou depurar? Use o **Genie Code**, com skills de desenvolvimento (padrões de código, tratamento de PII, templates de pipeline) em `.assistant/skills/`.
5. Prefira poucos Agents, bem delimitados: muitos Agents no workspace podem reduzir a precisão do roteamento.

### 9.6 Como se encaixam

- Devs constroem com o Genie Code (inclusive Genie Agents) e usuários de negócio consomem no Genie One [R8][R13].
- O Agent traz o conhecimento do domínio; a skill traz o fluxo [R11].
- A configuração é separada: workspace instructions do Genie One não afetam Genie Agents nem Genie Code [R13].
- A Unity Ontology é a camada de contexto compartilhada por Genie One e Genie Code [R3].
- Skills do Marketplace servem aos dois: no Genie One você pode pedir que expliquem fluxo, entradas e pré-requisitos; no Genie Code, ele usa as mesmas instruções ao inspecionar código [R12].
- Um usuário do Genie One com o entitlement Workspace access ou Databricks SQL pode transformar uma conversa em Genie Agent reutilizável [R13].

### 9.7 Skills dentro de Genie Agents?

- A documentação oficial de skills trata do chat do Genie One e do Genie Code [R1][R2].
- Um artigo de comunidade (05/10/2026) testou e viu o Genie Agent ignorar a skill; a autora ressalva que é observação do próprio workspace [R16].
- Nas fontes consultadas não há confirmação oficial de mudança desde então. Teste no seu workspace antes de contar com isso.

### 9.8 Custo (fontes de terceiros; confirme na página de preços da Databricks)

- Genie One e Genie Agents: sem cobrança de uso para usuários humanos até 31/01/2027 [R17][R18].
- Genie Code: 150 DBUs por usuário por mês incluídos; acima disso é cobrado, com 25% de desconto até a mesma data [R18][R17].
- Service principals não têm essa franquia [R17].
- O compute (SQL warehouse ou serverless) que o Genie aciona é cobrado à parte [R17].
- A janela promocional termina em 31/01/2027, cerca de 6 semanas depois deste levantamento.

---

## 10. Produção, governança e CI/CD

### 10.1 Pré-requisitos e previews

- **Unity Gateway Skills (Beta):** um admin do workspace liga na página Previews, ou um admin da conta liga **Enhanced Unity Gateway**. Workspaces com Compliance Security Profile precisam ligar **Unity Gateway Skills** no próprio workspace [R7].
- **Compartilhar pelo Genie One:** **Unity Gateway skills in Genie** [R1].
- **My Skills:** **Enable Per-user Home Volume** (workspace) e **Enhanced Unity AI Gateway** (conta) [R9].
- **Publicação por CLI:** workspace com Unity Catalog, schema em catálogo padrão com managed storage, Python 3.12 ou superior com `uv`, Databricks CLI e um agente de código com MCP [R6].

### 10.2 Privilégios

| Privilégio | Para quem | O que permite |
|---|---|---|
| USE CATALOG e USE SCHEMA | Todos que trabalham com a skill | Acessar o catálogo e o schema |
| CREATE VOLUME | Autores | Criar skills no schema |
| WRITE VOLUME + READ VOLUME | Autores | Enviar e atualizar conteúdo (WRITE sozinho não basta) |
| READ VOLUME | Consumidores | Ler e instalar a skill; é o que, na prática, a compartilha |
| MANAGE (na skill) | Quem compartilha | Alterar grants; o dono já tem |

Fontes: [R6][R7].

### 10.3 Estrutura de schemas [R7]

- Use um catálogo padrão do UC com managed storage.
- O conteúdo fica no managed location do schema; se não houver, no do catálogo; se também não houver, na raiz do metastore.
- Padrão sugerido: um catálogo dedicado (por exemplo, `skills`) com um schema por domínio ou time (`sql_skills`, `etl_skills`).

### 10.4 Publicação interativa com agente de código (CLI Unity Gateway) [R6]

```bash
uv tool install unity-gateway
ug configure --agents <agente> --workspace https://<host-do-workspace>
ug skills
databricks auth login --host https://<host-do-workspace> --profile <perfil>
```

- Agentes suportados: `claude`, `codex`, `gemini`, `opencode` e `copilot`.
- O servidor Skills MCP devolve os comandos da Databricks CLI para criar, enviar e finalizar a skill. Ele não executa nada: você ou o agente rodam localmente, então revise antes.
- Para atualizar, edite a pasta local e peça ao agente. Se você apagou arquivos, compare com o conteúdo publicado antes de finalizar.
- Uma skill criada no Genie Code pode ser baixada e publicada por esse caminho.

### 10.5 GitHub Action oficial (CI/CD) [R6]

A Action `databricks/unity-gateway/actions/publish-skills` publica a partir de um runner do GitHub depois do merge na branch de publicação, sem notebook, cluster nem job no Databricks.

**Setup (feito uma vez por um admin do Databricks e um admin do repositório)**

1. Service principal no workspace, com os privilégios da [seção 10.2](#102-privilégios) no schema de destino.
2. Federação de identidade de workload do GitHub (OIDC) nesse service principal, com o subject exato do environment. Nenhum client secret fica no GitHub.
3. Environment `production` no GitHub, restrito à branch de publicação (`main`).
4. Variáveis `DATABRICKS_HOST` e `DATABRICKS_CLIENT_ID`.
5. Runner Linux com rota até o workspace (IP access lists ou rede privada podem exigir um runner na sua rede).

**Como a Action mapeia o repositório**

- Cada subpasta de `skills/` que contém `SKILL.md` vira `catalog.schema.<nome-da-pasta>`.
- Para nomes customizados, pastas fora de `skills/` (como `.assistant/skills/`) ou vários schemas, use um arquivo `skills.yaml` de mapeamento.

**Esqueleto do passo da Action** (o workflow completo, com permissions, environment e variáveis, está em [R6])

```yaml
- uses: databricks/unity-gateway/actions/publish-skills@<sha-revisado>
  with:
    skills-directory: skills
    target-schema: <catalogo>.<schema>
    dry-run: "false"
```

**Exemplo mínimo de `skills.yaml`** (*exemplo deste guia, baseado no formato descrito em [R6]; confirme com `dry-run`*)

```yaml
version: 1
skills:
  - path: .assistant/skills/minha-skill
    target: <catalogo>.<schema>.minha-skill
```

**Pegadinhas**

- O nome da pasta define o identificador; o `name` do frontmatter continua obrigatório.
- Remover a pasta do repositório **não apaga** a skill no UC.
- `prune-files: 'true'` remove do UC os arquivos que deixaram de existir na pasta.
- O dono da skill é o service principal. Dê MANAGE no schema a quem vai compartilhar.
- A Action não concede acesso de leitura: conceda READ VOLUME depois.
- As atualizações não são atômicas.
- Fixe a Action num commit SHA revisado em vez de `@main`.
- O `dry-run` valida as pastas sem contactar o Databricks e não testa autenticação, rede nem permissões. Como o environment só aceita `main`, rode dry-runs manuais a partir da `main` e use o workflow de validação em PRs para as outras branches.

### 10.6 Sincronizar um repositório por notebook (sem workflow) [R6]

Um notebook agendado, com widgets `git_url`, `catalog`, `schema` e `branch` (e `git_credential_id` para repositório privado), cria as skills novas e atualiza as alteradas. Ele nunca apaga.

### 10.7 Consumo por outros agentes (MCP) [R5][R6][R12]

- A CLI Unity Gateway configura Claude Code, Codex, Gemini CLI, OpenCode e Copilot [R6].
- Para outros clientes MCP, o endpoint é `https://<workspace-hostname>/ai-gateway/skills/?schema=<catalogo>.<schema>`. O parâmetro `schema` pode se repetir, e as permissões do UC continuam valendo [R5].
- Unity Gateway Skills são diferentes das skills que `databricks aitools install` adiciona a agentes de código locais, que são mantidas pela Databricks [R5].
- Pelo Marketplace, dá para instalar skills de parceiros (por exemplo, a NVIDIA) no seu UC e usá-las no Genie One, no Genie Code e em agentes externos [R12].

### 10.8 Entre metastores e contas [R6][R7]

- Grants alcançam principals de workspaces ligados ao mesmo metastore. Para outro metastore, use OpenSharing (somente leitura) ou uma listagem no Databricks Marketplace [R6].
- Uma skill que está num share não pode ser apagada; remova-a dos shares antes [R7].

### 10.9 Auditoria e controles [R7]

- O UC registra operações de controle sobre skills (criar, atualizar, apagar, ler e mudar permissões) no audit log do sistema.
- Há GRANT policies com ABAC para skills (Beta), em vez de conceder privilégios skill a skill.

### 10.10 Layout de repositório recomendado (*síntese*)

```text
repo/
├── skills/
│   ├── skill-a/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   └── scripts/
│   └── skill-b/
│       └── SKILL.md
├── skills.yaml                 # opcional: nomes, targets e vários schemas
└── .github/workflows/
    ├── validate-skills.yml     # valida em PR
    └── publish-skills.yml      # publica após merge na main
```

- O mesmo layout atende a quatro usos: Git folder + *Add from workspace folder* apontando para `skills/` [R2]; upload da pasta inteira no Genie One [R1]; publicação por GitHub Action [R6]; e consumo por agentes externos via UC [R5].
- Se o repositório usar `.assistant/skills/` em vez de `skills/`, a doc indica o `skills.yaml` para pastas fora de `skills/` [R6]. Confirme com `dry-run`.

---

## 11. Linha do tempo

| Data | Evento | Fonte |
|---|---|---|
| Jun/2026 | Skills de usuário no Genie One (Public Preview) | [R10] |
| 05/10/2026 | Artigo de comunidade: no teste, o Genie Agent ignorou a skill | [R16] |
| Out/2026 | Upload de skills (Public Preview) e publicação no UC com Unity Gateway (Beta) | [R10] |
| 28/10/2026 | Comparativo oficial Genie One × Genie Code (Databricks Answers) | [R13] |
| Nov/2026 | O Genie One passa a listar skills de workspace e de pastas extras | [R10] |
| 16/11/2026 | Guia da Databricks para skills no Genie One | [R11] |
| 02/12/2026 | Genie Agents com subagents (Beta); Genie Code agentic com modelos hospedados pela Databricks | [R9] |
| 03/12/2026 | My Skills (Beta) | [R9] |
| 04/12/2026 | Escolha de modelo e esforço de raciocínio no Genie | [R9] |
| 10/12/2026 | Genie for Industries GA, com ontologia empacotada como skills da Databricks | [R9] |
| 17/12/2026 | Genie Ontology vira Unity Ontology; Genie Search vira Unity Search | [R9] |

---

## 12. Status, renomeações e lacunas

### 12.1 Status dos recursos

| Recurso | Status | Fonte |
|---|---|---|
| Skills de usuário no Genie One | Public Preview em jun/2026; a doc atual não rotula a criação | [R10][R1] |
| Upload Skills | Public Preview | [R1] |
| Compartilhar e publicar (Unity Gateway Skills) | Beta | [R1][R5] |
| My Skills | Beta | [R9] |
| GRANT policies (ABAC) para skills | Beta | [R7] |
| Subagents em Genie Agents | Beta | [R9] |
| Genie for Industries (skills da Databricks) | GA desde 10/12/2026 | [R9] |

### 12.2 Renomeações (úteis para ler fontes antigas)

- Databricks One virou Genie One, e Databricks Assistant virou Genie Code [R17].
- Genie Spaces viraram Genie Agents [R8].
- Genie Ontology virou Unity Ontology, e Genie Search virou Unity Search, em 17/12/2026 [R9].

### 12.3 Lacunas e incertezas

- **Skills em Genie Agent:** sem documentação oficial; só o teste de comunidade [R16].
- **Scripts em skills no Genie One:** a doc do Genie One não detalha a execução [R1][R16].
- **Comportamentos de interface** (interruptor por skill, salvar resposta como skill) vêm só da comunidade [R16]. A autora diz que são observações do próprio workspace e que a explicação sobre menos chamadas ao LLM é interpretação dela.
- **Custos** vêm de terceiros ([R17], [R18]) e têm prazo (31/01/2027).
- **Regras da Anthropic** (palavras reservadas em `name`, nome qualificado de ferramentas MCP) não foram verificadas para o Genie One [R15].
- **Páginas lidas só pelo trecho exibido na busca:** [R8], [R10], [R12] e [R18]. Confirme os detalhes que dependem delas na página original.

---

## 13. Referências

Todas as páginas foram consultadas em 18/12/2026. Os marcadores [R1] a [R18] usados ao longo do guia apontam para esta lista.

### 13.1 Documentação oficial da Databricks

- **[R1] Skills in Genie One** (Databricks on AWS; atualizada em 15/12/2026)
  <https://docs.databricks.com/aws/en/genie-one/skills>
  *Serve para:* criação, upload, escopos, compartilhamento, limites e invocação de skills no Genie One.

- **[R2] Extend Genie Code with agent skills** (Databricks on AWS; atualizada em 10/12/2026)
  <https://docs.databricks.com/aws/en/genie-code/skills>
  *Serve para:* skills no Genie Code, pastas extras, `@` mention e boas práticas oficiais.

- **[R3] Chat in Genie One** (Databricks on AWS; atualizada em 15/12/2026)
  <https://docs.databricks.com/aws/en/genie-one/chat>
  *Serve para:* como o chat roteia perguntas, Unity Ontology, memory e limitações.

- **[R4] Customize Genie Code with custom instructions** (Databricks on AWS; atualizada em 09/11/2026)
  <https://docs.databricks.com/aws/en/genie-code/instructions>
  *Serve para:* instruções de usuário e de workspace, AGENTS.md / CLAUDE.md e o limite de 20.000 caracteres.

- **[R5] Skills support in Unity Gateway** (Databricks on AWS; atualizada em 15/12/2026)
  <https://docs.databricks.com/aws/en/agents/uc-skills/>
  *Serve para:* conceito de Unity Gateway Skills e acesso por MCP.

- **[R6] Tutorial: Create and share Unity Gateway Skills** (Databricks on AWS; atualizada em 15/12/2026)
  <https://docs.databricks.com/aws/en/agents/uc-skills/create-share-uc-skills>
  *Serve para:* publicação por CLI, compartilhamento, GitHub Action e sincronização por notebook.

- **[R7] Govern skills** (Databricks on AWS; atualizada em 15/12/2026)
  <https://docs.databricks.com/aws/en/ai-gateway/govern-skills>
  *Serve para:* privilégios, schemas, auditoria, ABAC e compliance.

- **[R8] Create and manage a Genie Agent** (Databricks on AWS; lida pelo trecho da busca)
  <https://docs.databricks.com/aws/en/genie-agents/set-up>
  *Serve para:* o que é um Genie Agent (antigo Genie Space) e seus requisitos.

- **[R9] Release notes: December 2026** (Databricks on AWS; atualizada em 17/12/2026)
  <https://docs.databricks.com/aws/en/release-notes/product/2026/december>
  *Serve para:* novidades de dezembro/2026 (My Skills, Genie for Industries, renomeações, subagents).

- **[R10] AI/BI and Genie One release notes 2026** (Azure Databricks, Microsoft Learn; lida pelo trecho da busca)
  <https://learn.microsoft.com/en-us/azure/databricks/ai-bi/release-notes/2026>
  *Serve para:* linha do tempo de skills no Genie One entre junho e novembro de 2026.

### 13.2 Conteúdo oficial da Databricks (blog e Answers)

- **[R11] Teach Genie One your workflows: The ultimate guide for skills in Genie One** (blog da Databricks; 16/11/2026)
  <https://www.databricks.com/blog/teach-genie-one-your-workflows-ultimate-guide-skills-genie-one>
  *Serve para:* quando criar skill, mapear o fluxo, rigidez, skills encadeadas, testes, compartilhamento e agendamento.

- **[R12] Make your agents experts with Databricks Marketplace skills** (blog da Databricks; lido pelo trecho da busca)
  <https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills>
  *Serve para:* skills do Marketplace e uso em Genie One, Genie Code e agentes externos.

- **[R13] What's the difference between Genie One and Genie Code?** (Databricks Answers; 28/10/2026)
  <https://answers.databricks.com/difference-between-genie-one-genie-code>
  *Serve para:* comparativo oficial e encaixe com Genie Agents.

### 13.3 Padrão aberto e guia do fornecedor

- **[R14] Agent Skills specification** (agentskills.io; especificação viva)
  <https://agentskills.io/specification>
  *Serve para:* formato do `SKILL.md`, campos do frontmatter, pastas e carregamento progressivo.

- **[R15] Skill authoring best practices** (Anthropic, Claude Platform Docs; documentação viva)
  <https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices>
  *Serve para:* boas práticas e anti-padrões gerais de skills. É guia da Anthropic: nem todas as regras estão confirmadas para o Genie One.

### 13.4 Comunidade e terceiros

- **[R16] Skills in Databricks: Fewer LLM Calls, Lower Latency, Lower Cost** (Databricks Community Articles, no Medium; 05/10/2026; autora: Ishwarya Modika)
  <https://medium.com/databrickscommunity/skills-in-databricks-fewer-llm-calls-lower-latency-lower-cost-008a63d2ffbd>
  *Serve para:* observações práticas de workspace e o teste do Genie Agent ignorando a skill. **Comunidade, não oficial.**

- **[R17] Databricks Genie Explained: What It Is and Which Tool to Use** (SELECT; 24/08/2026; autor: Olivier Soucy)
  <https://select.dev/blog/databricks-genie-explained-what-it-is-and-which-tool-to-use>
  *Serve para:* heurística de escolha entre as ferramentas, renomeações e notas de custo. **Terceiros.**

- **[R18] Genie One vs Genie Agents vs Genie Code Explained** (brickster.ai; lido pelo trecho da busca)
  <https://www.brickster.ai/articles/genie-one-agents-code-compared>
  *Serve para:* onde cada ferramenta vive e a tabela de custos. **Terceiros.**

---

## Apêndice A: prompts prontos

*Prompts criados para este guia a partir das práticas de [R11] e [R15]. Troque o que está entre colchetes.*

**A.1 Criar uma skill com entrevista**

```text
Quero criar uma skill para [tarefa]. O fluxo, nas minhas palavras:
[descreva o processo de ponta a ponta]

Antes de escrever qualquer coisa, me entreviste sobre: quando a skill deve ser usada (o que alguém diria), que dados, Genie Agents ou ferramentas ela usa, a ordem dos passos, onde é preciso aprofundar, o que deve ser checado sempre, como deve ser o resultado (formato, tamanho, tom, destino) e em que pontos eu quero revisar.
Depois escreva a skill e me mostre o SKILL.md para eu revisar.
```

**A.2 Corrigir em conversa**

```text
Na saída acima, [o que estava errado]. O esperado era [o que você queria].
Atualize a skill para sempre [regra] e rode de novo [caso de teste].
```

**A.3 Salvar o exemplo de referência**

```text
Esse resultado ficou como eu queria. Salve-o na skill como exemplo de referência e atualize o SKILL.md para apontar para ele.
```

**A.4 Revisar uma skill contra o checklist**

```text
Revise a skill [nome] contra este checklist: name igual ao nome da pasta; description em terceira pessoa, com o que faz, quando usar e termos-gatilho; SKILL.md com menos de 500 linhas; referências a um nível de profundidade; só arquivos de texto; nenhuma lista de opções sem default; nenhuma informação com data; terminologia consistente.
Liste os problemas e proponha as correções, sem alterar nada ainda.
```

**A.5 Definir o comportamento em execução agendada**

```text
Esta skill normalmente pausa para a minha revisão. Em execuções agendadas, quando ninguém responder, [o que fazer: por exemplo, entregar o rascunho marcado como "não revisado" e listar as dúvidas no final].
```
