# PROJECT_CONTEXT — DataPrep

Documento de continuidade para retomar o desenvolvimento em novas conversas.
Data da análise: 2026-11-10.

## Legenda das fontes

Cada afirmação importante indica de onde vem:

- **[CÓDIGO]** — confirmado ao ler os ficheiros do repositório clonado.
- **[README]** — declarado no README do repositório (pode estar desatualizado face ao código).
- **[MEMÓRIA]** — vem do contexto importado do ChatGPT / memória do utilizador; não foi confirmado no código, a menos que se diga o contrário.
- **[AVALIAÇÃO]** — conclusão ou juízo técnico, não um facto do código.
- **[NÃO VERIFICADO]** — não foi possível confirmar.

Regra de uso: nada marcado como planeado deve ser tratado como concluído.

---

## 8. Último commit analisado (no topo, para referência rápida)

- Repositório: https://github.com/alvaroteixeiramonteiro-dev/DataPrep (público, ramo `main`). **[CÓDIGO]**
- Último commit analisado: `7db9335` — "Merge branch 'main' of https://github.com/alvaroteixeiramonteiro-dev/DataPrep", 2026-10-28. **[CÓDIGO]**
- Último commit com alterações de conteúdo: `811cab7` — "Integrate CSV structural validation into the web page", 2026-10-28. **[CÓDIGO]**
- Histórico completo: 16 commits, de 2026-10-18 (`0c20287`, Initial commit) a 2026-10-28. **[CÓDIGO]**
- Em 2026-11-10 não existiam commits novos no remoto face ao que foi analisado. **[CÓDIGO]**
- Antes de continuar: confirmar que a cópia local do utilizador está no mesmo commit (`git log -1`, `git status`). **[NÃO VERIFICADO]**

Histórico resumido (do mais antigo ao mais recente):

| Data | Commit | Assunto |
|---|---|---|
| 2026-10-18 | 0c20287 | Initial commit |
| 2026-10-18 | 5dd2de0 | Estrutura da solução e modelos de diagnóstico |
| 2026-10-18 | 8656dec | Documentação de severidade e modelos de diagnóstico |
| 2026-10-21 | b96b9d6 | Regra de campo obrigatório e testes |
| 2026-10-21 | 3bc1048 | Regra de comprimento máximo e testes |
| 2026-10-21 | 974568e | Regra de inteiro e testes |
| 2026-10-21 | a565e4d | Combinação das regras de campo e testes de orquestração |
| 2026-10-22 | 5b5b00f | Leitor de CSV com valores originais e linhas físicas |
| 2026-10-22 | 71275da | Validação da estrutura dos registos e regras dos campos mapeados |
| 2026-10-22 | 4f82701 | Validação de cabeçalhos e deteção de ficheiros sem dados |
| 2026-10-22 | 64a7c44 | Erros de sintaxe CSV convertidos em diagnósticos |
| 2026-10-27 | 51cb108 | Leitura UTF-8 e diagnósticos de codificação |
| 2026-10-27 | 2854eed | Traduções da página CSV |
| 2026-10-28 | 6083d00 | Documentação (README) de funcionalidades, arquitetura e roadmap |
| 2026-10-28 | 811cab7 | Integração da validação estrutural na página web |
| 2026-10-28 | 7db9335 | Merge |

---

## 1. Objetivo e âmbito do projeto

- Ferramenta para inspecionar, validar e preparar ficheiros CSV antes de os importar para bases de dados relacionais, com diagnósticos estruturados e orientação de correção. **[README]**
- Descrição do repositório no GitHub: "CSV data preparation and validation tool with actionable diagnostics and PostgreSQL import." **[CÓDIGO]** (página do repositório)
- Projeto público de portefólio, em desenvolvimento incremental e sem licença definida. **[README]**
- O README classifica o estado como **"Early development"**. **[README]**
- Contexto da memória: projeto em .NET 10 para "conversão de CSV para SQL". **[MEMÓRIA]** O repositório é hoje, de facto, uma ferramenta de **leitura e validação**; não existe conversão nem importação para SQL (ver secção 3 e 4). **[CÓDIGO]**
- Fluxo desejado segundo o contexto importado: carregar CSV → mapear colunas → aplicar regras → diagnósticos → pré-visualizar → importar para BD → relatório. **[MEMÓRIA]** Só os passos "carregar", "diagnósticos" (estruturais) e "pré-visualizar" existem na interface. **[CÓDIGO]**

---

## 2. Arquitetura e tecnologias

**Tecnologias** **[CÓDIGO]**

- C# / .NET 10 (`net10.0` nos quatro projetos), `Nullable` e `ImplicitUsings` ativos.
- ASP.NET Core Razor Pages, com Bootstrap, jQuery e jQuery Validation em `wwwroot/lib` (modelo por omissão).
- CsvHelper 33.1.0 (projeto Infrastructure).
- xUnit 2.9.3, Microsoft.NET.Test.Sdk 17.14.1, coverlet.collector 6.0.4 (projeto Tests).
- Solução em formato `.slnx`.

**Projetos e dependências** **[CÓDIGO]**

| Projeto | Papel | Depende de |
|---|---|---|
| `DataPrep.Core` | Regras de validação e modelos de diagnóstico; sem pacotes externos | — |
| `DataPrep.Infrastructure` | Leitura de CSV e validação estrutural (`Csv/`) | Core |
| `DataPrep.Web` | Razor Pages, localização, página `/Csv` | Core, Infrastructure |
| `DataPrep.Tests` | Testes xUnit | Core, Infrastructure |

**Componentes principais** **[CÓDIGO]**

- Core / `Validation`: `FieldMapping`, `FieldValidationRequest`, `FieldValidator`, `ValidationIssue`, `ValidationSeverity`; regras em `Rules/`: `RequiredFieldRule`, `MaxLengthRule`, `IntegerRule`.
- Infrastructure / `Csv`: `CsvDataReader`, `CsvReadResult`, `CsvDataRecord`, `CsvValidationService`.
- Web: `Pages/Csv.cshtml(.cs)`, `Program.cs`, recursos `Resources/Pages/CsvModel.resx` e `CsvModel.pt-PT.resx`.

**Fluxo atual na página `/Csv`** **[CÓDIGO]**

1. O formulário envia ficheiro, separador, indicação de cabeçalho e (sem cabeçalho) o número esperado de colunas.
2. `CsvModel.OnPost` valida ficheiro, tamanho, separador e número de colunas.
3. `CsvDataReader.Read` lê o CSV em memória.
4. Se a leitura estiver completa, `CsvValidationService.Validate` é chamado **com uma lista vazia de mapeamentos**, ou seja, só valida a estrutura.
5. A página mostra os diagnósticos do ficheiro inteiro e a pré-visualização dos primeiros 20 registos.

---

## 3. Funcionalidades efetivamente implementadas

Todas confirmadas por leitura do código. **Não foi possível compilar nem executar os testes** (ver secção 6), pelo que "implementado" significa "o código existe", não "verificado em execução".

**Leitura de CSV** **[CÓDIGO]**
- Separadores `;`, `,` e tab; ficheiro com ou sem cabeçalho.
- UTF-8 estrito (bytes inválidos geram diagnóstico `validation.csv_encoding` em `ReadFile`).
- Guarda número do registo (sem contar o cabeçalho) e linha física inicial/final de cada registo, incluindo campos com quebras de linha.
- Valores originais preservados (sem trim).
- Erros de sintaxe viram `validation.csv_syntax`, com coluna, campo (se conhecido) e fragmento bruto.

**Validação estrutural (integrada na página)** **[CÓDIGO]**
- Ficheiro vazio (`validation.empty_file`).
- Cabeçalho vazio (`validation.header_required`) e repetido (`validation.duplicate_header`).
- Ficheiro só com cabeçalho (`validation.no_data_records`).
- Registo com número de colunas incorreto (`validation.column_count`).

**Regras de campo (existem no Core e no serviço; NÃO são usadas pela página)** **[CÓDIGO]**
- Obrigatório (`validation.required`): vazio ou só espaços falha.
- Comprimento máximo (`validation.max_length`).
- Inteiro (`validation.integer`): intervalo de `long`.
- `FieldValidator` combina as três; `CsvValidationService` aplica-as aos campos mapeados.

**Interface e localização** **[CÓDIGO]**
- Página `/Csv` com upload (ficheiro até 5 MiB; pedido até 6 MiB), pré-visualização de 20 registos e lista de diagnósticos.
- pt-PT (omissão) e `en`, escolhidos pelo parâmetro de URL `culture`. Os dois `.resx` têm o mesmo conjunto de 49 chaves.

**Testes** **[CÓDIGO]**
- 34 métodos com `[Fact]`/`[Theory]` em 7 ficheiros (leitor, leitura de ficheiro, serviço de validação, validador de campos e as três regras). Contagem por atributos; um `[Theory]` pode gerar vários casos. Conteúdo dos testes **não** foi lido por completo. **[NÃO VERIFICADO]**

---

## 4. Funcionalidades planeadas, mas ainda não implementadas

Origem: roadmap do README **[README]** e fluxo desejado **[MEMÓRIA]**. Nada desta lista existe no código.

- Ligar as regras de campo ao fluxo web (a página passa mapeamentos vazios). **[CÓDIGO]**
- Interface de mapeamento coluna de origem → campo de destino. O modelo `FieldMapping` existe, a interface não. **[CÓDIGO]**
- Mais regras de campo e de dataset. **[README]**
- Relatórios de validação detalhados e orientação de correção mais completa. **[README]**
- Operações de preparação/transformação de dados. **[README]**
- Importação controlada para base de dados relacional (PostgreSQL referido na descrição do repositório). **[README]** Não existe nenhum pacote de base de dados nem código de ligação. **[CÓDIGO]**
- Mais testes, melhor tratamento de erros, desempenho, acessibilidade e mais idiomas. **[README]**
- Licença do software (o README diz que não foi especificada). **[README]**

**Divergência com a memória:** o contexto importado menciona uma regra **NumericRange**. **Não existe** no código; existem `MaxLengthRule` e `IntegerRule`. Tratar NumericRange como ideia por definir. **[CÓDIGO vs MEMÓRIA]**

---

## 5. Decisões técnicas identificáveis no código

**Arquitetura** **[CÓDIGO]**
- Core sem dependências; leitura de ficheiros e CsvHelper ficam na Infrastructure; a interface só traduz.
- Diagnósticos sem texto traduzido: `ValidationIssue` leva `RuleCode`, `CorrectionCode` e `Parameters`; a página traduz por chave (`T[issue.RuleCode]`).
- `Parameters` usa representação estável e independente do idioma (`CultureInfo.InvariantCulture`).
- `ValidationSeverity` tem `Warning` (não bloqueia) e `Error` (bloqueia); só `Error` é usado.

**Convenções de posição** **[CÓDIGO]**
- Registo, coluna e linhas contam a partir de 1; o número do registo exclui o cabeçalho; as linhas físicas incluem-no.
- Sem cabeçalho, o nome de origem é `column_N`.

**Leitura de CSV** **[CÓDIGO]**
- CsvHelper em `CsvMode.RFC4180`, com `HasHeaderRecord = false` (o cabeçalho é tratado manualmente), `TrimOptions.None` e `IgnoreBlankLines = false`.
- A leitura pára no primeiro erro de sintaxe, sem tentar recuperar o alinhamento.
- UTF-8 estrito; sem deteção automática de outras codificações.
- Os registos ficam todos em memória; o upload não é guardado no servidor.

**Validação** **[CÓDIGO]**
- Uma leitura incompleta devolve só os `ReadIssues`, sem diagnósticos adicionais.
- Os cabeçalhos têm de estar corretos antes de se validarem os dados (se houver erros de cabeçalho, devolve só esses).
- Cabeçalhos comparados com `StringComparer.Ordinal` ("nome" ≠ "Nome").
- Cada coluna de origem só pode ser mapeada uma vez.
- Registos com número de colunas errado geram `validation.column_count` e ficam de fora das regras de campo.
- Uma regra não duplica o erro de outra: `MaxLengthRule` e `IntegerRule` ignoram valores vazios, deixando isso à regra de obrigatoriedade.
- `RequiredFieldRule` trata texto só com espaços como vazio. `IntegerRule` aceita sinal inicial, sem espaços nem decimais, e usa `long` com cultura invariável.
- `MaxLengthRule` conta unidades UTF-16 (`string.Length`); a compatibilidade com limites SQL fica para quando houver esquema de destino (comentado no código).
- Configuração inválida (por exemplo limite negativo, coluna fora do intervalo) lança exceção; dados inválidos geram diagnósticos.

**Web** **[CÓDIGO]**
- Idioma por omissão pt-PT, escolhido pelo parâmetro `culture`; recursos em `Resources/`.
- Pré-visualização limitada a 20 registos, mas os diagnósticos cobrem o ficheiro inteiro.
- `CsvDataReader` e `CsvValidationService` registados como `Transient`.

---

## 6. Problemas conhecidos e limitações

**Limitações declaradas** **[README]**: upload até 5 MiB; só UTF-8; registos em memória; pré-visualização de 20 registos; parsing bem-sucedido não garante validação de campos; importação para BD não implementada; interface em fase inicial.

**Problemas observados no código** **[CÓDIGO]**
1. A página passa `Array.Empty<FieldMapping>()` ao serviço, por isso as regras de campo nunca correm na web.
2. Os `.resx` não têm as chaves de `validation.required`, `validation.max_length`, `validation.integer`, `validation.csv_encoding` nem das correções `correction.provide_value`, `shorten_value`, `provide_integer`, `save_as_utf8`. Quando estes diagnósticos chegarem à página, `T[issue.RuleCode]` mostraria a chave em bruto. Também não são apresentados os parâmetros `maxLength`, `actualLength`, `minValue`, `maxValue`.
3. Codificação inválida tratada em dois caminhos: `ReadFile` devolve um diagnóstico; a página apanha a exceção e mostra uma mensagem simples.
4. `Warning` existe mas nunca é usado.
5. `Program.cs` coloca `UseRequestLocalization` depois de `UseRouting`/`UseAuthorization`.
6. O comentário XML de `ExpectedColumnCount` em `Csv.cshtml.cs` perdeu a abertura `<summary>`.
7. O README está parcialmente desatualizado: refere só a regra de campo obrigatório (existem três) e não lista a validação estrutural integrada no commit seguinte (`811cab7`).
8. Não há testes da camada Web, CI visível nem licença.

**Avaliações** **[AVALIAÇÃO]**
- Cada regra nova obriga a alterar `FieldMapping`, `FieldValidationRequest`, `FieldValidator` e `CsvValidationService`, porque as opções estão duplicadas. Convém reduzir isto antes de acrescentar mais regras.
- Quando os mapeamentos vierem do formulário, configurações inválidas não devem terminar em exceção (erro 500), mas em mensagem ao utilizador.

**Não verificado** **[NÃO VERIFICADO]**
- `dotnet build` e `dotnet test`: o SDK .NET não existe no ambiente de análise. Não se sabe se compila nem se os 34 testes passam.
- Comportamento em execução da página `/Csv` (nunca foi corrida).
- Conteúdo detalhado dos testes e qualidade das traduções (só se comparou o conjunto de chaves dos dois `.resx`).
- Se `bin/` e `obj/` estão corretamente ignorados no `.gitignore`.
- Estado de Issues, Pull Requests e Actions no GitHub.
- Se a cópia local do utilizador está sincronizada com o remoto.

---

## 7. Próximas tarefas, ordenadas por prioridade

Sugestão **[AVALIAÇÃO]**, coerente com o roadmap do README e com o estilo de trabalho do utilizador (passos pequenos, um commit por funcionalidade verificada).

1. **Fixar a linha de base**: o utilizador corre `dotnet build` e `dotnet test` no seu ambiente e regista o resultado. Sem isto, tudo o resto assenta em suposições.
2. **Completar as traduções** (pt-PT e en) dos códigos de regra e de correção das regras de campo e decidir como apresentar os seus parâmetros.
3. **Ligar as regras de campo à página `/Csv`**: formulário simples, por coluna, para marcar obrigatório / tamanho máximo / inteiro; a página constrói a lista de `FieldMapping`. Converter configurações inválidas em mensagens em vez de exceções.
4. **Unificar o tratamento de codificação inválida** num só caminho.
5. **Reduzir a duplicação** entre `FieldMapping` e `FieldValidationRequest` antes de criar mais regras.
6. **Decidir as regras seguintes** (decimal, intervalo numérico, datas, duplicados) e só então atualizar o README e este documento.
7. **Importação para PostgreSQL**: exige desenho próprio (leitura do esquema de destino, transação, relatório final) e decisão sobre bibliotecas. Não iniciar sem passar pelos pontos anteriores.
8. Qualidade contínua: testes da camada Web, CI, licença, melhorias de desempenho e acessibilidade.

---

## Notas de colaboração (da memória) **[MEMÓRIA]**

- O utilizador prefere orientação passo a passo, com explicação da lógica antes da solução e sem código completo, salvo pedido explícito.
- Prefere que o código seja revisto primeiro, com erros concretos e alterações graduais.
- Trabalha em passos pequenos e verificáveis, com commits por etapa.
- Distingue factos confirmados, hipóteses e tarefas pendentes e prefere confirmar o estado real do repositório antes de avançar.
- Trabalha sobretudo em Windows 11, com Visual Studio e VS Code.
- Perfil: estudante de CET em Programação, Tecnologias e Sistemas de Informação; português europeu.

## Como atualizar este documento

Ao iniciar uma nova sessão, confirmar o último commit (`git log -1`) e comparar com a secção 8. Se houver commits novos, rever as secções 3, 4, 6 e 7 e mover para "implementado" apenas o que estiver no código e verificado.
