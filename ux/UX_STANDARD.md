# UX STANDARD: Corehub

> Fonte canônica de UX de todos os sistemas da Corehub. Versão: 1.0.0. Idioma: português (Brasil).
>
> **Versão oficial.** Esta é a cópia que vale, mantida no repositório `corehub-assets`, pasta `ux/`. Cada projeto Corehub recebe uma cópia, marcada no topo com a versão de origem. Quando o padrão muda, a mudança é feita aqui primeiro e as cópias são atualizadas a partir daqui.

## Metadata

| Campo | Valor |
|---|---|
| Projeto | Corehub (todos os sistemas); primeiro uso: Portal de Pedidos de NFS-e |
| Versão | 1.0.0 |
| Data | 2026-12-09 |
| Responsável | Carlos Júnior |
| Status | Approved |
| Local | Versão oficial em `corehub-assets` (pasta `ux/`); cópia na pasta do SDD de cada projeto |
| Modo | Criação |

## Como usar esta fonte canônica

- `DEFINE` define o que a feature precisa fazer.
- Este `UX_STANDARD` define como a experiência deve se comportar.
- `UX_REVIEW_TEMPLATE` define como documentar a revisão.
- A `ux-review` pode sugerir mudanças, mas não altera este arquivo automaticamente.

## Produto e contexto

A Corehub constrói sistemas e automações de uso interno para a equipe do escritório contábil. São portais e painéis em que a equipe lança, confere, aprova e processa documentos fiscais e operacionais, muitas vezes em lote. Várias ações geram obrigação fiscal irreversível (emitir, cancelar, aprovar). O padrão vale para todos os sistemas Corehub. O primeiro uso é o Portal de Pedidos de NFS-e, em que a equipe lança pedidos, a IA monta as notas e o Emissor aprova e emite em lote.

## Usuários e contextos de uso

| Público | Objetivo | Frequência | Nível técnico | Dispositivo/contexto | Risco principal |
|---|---|---|---|---|---|
| Equipe do escritório (ex.: Solicitante, Emissor, Administrador no portal de NFS-e) | Processar pedidos e documentos com rapidez e sem erro | Diária, várias horas por dia | Usuário de negócio, sem formação em TI; conhece o domínio fiscal | Somente computador, monitor a partir de 1280 px; celular fora do escopo | Gerar obrigação fiscal errada ou duplicada; perder o rastro do que foi processado |

Clientes do escritório e compradores externos estão **fora do público desta versão**. Um produto para eles exigirá regras novas numa versão futura do padrão.

## Referências de experiência

| Referência | Tipo | Observado | Desejado pelo usuário | Decisão canônica |
|---|---|---|---|---|
| Stripe | Produto | Tom sério; informação complexa bem agrupada; erros que dizem o que fazer | Sério e profissional, com clareza nos dados fiscais | Tom sério e direto (UX-COPY-001, UX-COPY-002); dados com formato e alinhamento consistentes (UX-DATA-001) |
| Linear | Produto | Listas densas e rápidas; atalhos de teclado; modo escuro bem resolvido | Listas compactas, rapidez em lote, opção de modo escuro | Densidade meio-termo (UX-VIS-006); atalhos em lote (UX-INT-004); claro e escuro (UX-VIS-004) |
| Ícone Corehub | Material interno | Símbolo de conexão em rosa #F6014E | Usar a cor da marca | Dois tons de rosa, por contraste (UX-VIS-001) |

As referências inspiram princípios. Não autorizam copiar telas, componentes, cores ou marca desses produtos.

## North Star da experiência

A equipe processa um lote inteiro com confiança: vê tudo o que importa numa tela densa e organizada, sabe exatamente o que cada ação vai causar antes de confirmar, e nunca perde o resultado do que foi feito.

## Princípios universais obrigatórios

| ID | Regra | Como verificar | Severidade-base | Origem | Estado |
|---|---|---|---|---|---|
| UX-CORE-001 | A tarefa principal deve ser compreendida sem manual, tour obrigatório ou tooltip-muleta. | Usuário novo identifica objetivo e próximo passo pela interface. | MUST | Universal | Active |
| UX-CORE-002 | Estados relevantes devem ser inequívocos. | Salvo, pendente, processando, concluído e erro não se confundem. | MUST | Universal | Active |
| UX-CORE-003 | A ação principal deve ser evidente em cada contexto. | Ação primária não compete visualmente com secundárias equivalentes. | MUST | Universal | Active |
| UX-CORE-004 | Erros previsíveis devem ser prevenidos e recuperáveis. | Erros acionáveis oferecem orientação, retry, undo ou alternativa adequada. | MUST | Universal | Active |
| UX-CORE-005 | Acessibilidade deve ser considerada desde o início. | Teclado, foco, labels, contraste, toque e sinais não dependentes apenas de cor são verificáveis. | MUST | Universal | Active |
| UX-CORE-006 | Responsividade deve preservar a tarefa. | Prioridade, ordem de leitura, legibilidade e capacidade de agir sobrevivem à mudança de viewport dentro do alcance definido em UX-RESP-001. | MUST | Universal | Active |
| UX-CORE-007 | Ações relevantes devem produzir feedback perceptível. | Usuário entende que o sistema recebeu, processou ou concluiu a ação. | MUST | Universal | Active |
| UX-CORE-008 | Intenções iguais devem usar padrões consistentes. | Mesma intenção usa linguagem, componente e comportamento equivalentes. | SHOULD | Universal | Active |
| UX-CORE-009 | Dark patterns são proibidos. | Não há consequência escondida, urgência falsa ou fricção deliberada para impedir escolha legítima. | MUST | Universal | Active |
| UX-CORE-010 | Estados de sistema fazem parte da feature. | Loading, empty, error, success, partial data, permission denied e disabled estão definidos quando aplicáveis. | MUST | Universal | Active |

## Princípios específicos do projeto

Os dois pilares específicos da Corehub, definidos nas seções abaixo:

- **Saber o que vai acontecer antes de confirmar:** UX-INT-001 (confirmação com quantidade, valor total e prestadores) e UX-INT-002 (sem envio duplicado).
- **Nunca perder o que foi feito:** UX-DATA-004 (item processado nunca some) e UX-INT-003 (lote não para por erro de um item).

## Hierarquia, densidade e visual

Densidade meio-termo: listas e lotes são compactos (como uma planilha bem organizada); telas de um item só (lançar, editar, corrigir) são espaçosas e focadas no item. Fundo neutro; a cor da marca aparece só onde há destaque real.

### Regras verificáveis

| ID | Regra | Como verificar | Severidade-base | Origem | Estado |
|---|---|---|---|---|---|
| UX-VIS-002 | No máximo 1 botão na cor de destaque por tela: a ação principal. As demais ações usam cinza ou contorno. | Contar botões preenchidos com a cor de destaque em cada tela: no máximo 1. | MUST | Usuário | Active |
| UX-VIS-005 | O logo da Corehub aparece no topo de toda tela, sem competir com o conteúdo. | Logo presente no cabeçalho; não é maior nem mais saturado que a ação principal da área de trabalho. | SHOULD | Usuário (DEFINE do portal) | Active |
| UX-VIS-006 | Listas são compactas (linha baixa, várias colunas lado a lado); telas de um item só são espaçosas. | Lista mostra os campos-chave em colunas sem rolagem horizontal a 1280 px; tela de edição agrupa campos com respiro. | SHOULD | Usuário + Referência confirmada (Linear) | Active |

## Cor, tokens e temas

Somente as cores confirmadas pelo responsável. Neutros (fundos, bordas, cinzas) e cores de status ainda não têm valor fixo: cada projeto escolhe valores que cumpram UX-A11Y-001 até uma versão futura deste padrão fixá-los.

| ID | Papel semântico | Token/valor | Uso | Contraste/critério | Estado |
|---|---|---|---|---|---|
| UX-VIS-001 | Regra de uso da marca | — | Rosa original só em logo, ícones e destaques grandes; botões com texto e links usam o tom de ação do modo vigente | Texto sobre a cor ou na cor com contraste ≥ 4,5:1 | Active (MUST) |
| UX-VIS-010 | Marca | `#F6014E` | Logo, ícones, destaques grandes | 4,17:1 sobre branco: proibido para texto normal | Active |
| UX-VIS-011 | Ação (modo claro) | `#E0004A` | Botão principal (texto branco), links | 4,92:1 com branco | Active |
| UX-VIS-012 | Ação (modo escuro) | `#FF3D6E` | Botão principal e links no modo escuro | 5,47:1 sobre fundo `#121214` | Active |
| UX-VIS-004 | Temas | Claro (padrão) e escuro (opção do usuário) | Toda tela existe nos dois modos | Toda tela é conferida nos dois modos antes da aprovação (MUST) | Active |

## Tipografia e espaçamento

| ID | Regra | Como verificar | Severidade-base | Estado |
|---|---|---|---|---|
| UX-VIS-003 | Fonte Inter em todo o sistema, com algarismos tabulares (alinhados em coluna) em tabelas e campos de valor. | Inspecionar a fonte; em coluna de valores, as vírgulas decimais ficam alinhadas verticalmente. | MUST | Active |

## Navegação e arquitetura de informação

Sem regra própria nesta versão; valem UX-CORE-001, UX-CORE-003 e UX-CORE-008.

## Interação e feedback

| ID | Regra | Como verificar | Severidade-base | Estado |
|---|---|---|---|---|
| UX-INT-001 | Toda ação que gera obrigação (emitir, cancelar, aprovar) pede confirmação mostrando quantidade, valor total e prestadores envolvidos; o botão de confirmação repete a ação, nunca "OK". | A confirmação exibe, por exemplo, "Emitir 12 notas · R$ 48.300,00 · 3 prestadores", e o botão diz "Emitir 12 notas". | MUST | Active |
| UX-INT-002 | O botão de uma ação que grava ou envia trava no primeiro clique até a resposta, impedindo clique duplo e envio duplicado. | Clicar duas vezes rápido gera um único envio; o botão mostra estado de processamento. | MUST | Active |
| UX-INT-003 | Processamento em lote não para por erro de um item; o resultado final mostra quantos deram certo, quantos falharam e o motivo de cada falha. | Lote com 1 item inválido conclui os demais; o resumo informa as contagens e o motivo por item. | MUST | Active |
| UX-INT-004 | Ações de lote têm atalhos de teclado (selecionar todos, aprovar, buscar), listados numa ajuda aberta por "?". | Atalhos funcionam e aparecem na ajuda "?". | SHOULD | Active |

## Estados obrigatórios

| ID | Estado | Regra | Como verificar | Severidade-base |
|---|---|---|---|---|
| UX-STATE-001 | Loading | Processo demorado mostra progresso real ("Emitindo 4 de 12"), não só um indicador girando. | Durante um lote, o contador avança conforme o estado real. | MUST |
| UX-STATE-002 | Empty | Lista vazia diz por que está vazia e qual o próximo passo ("Nenhum pedido hoje — Lançar pedido"). | Lista sem itens exibe motivo e ação. | MUST |
| UX-STATE-003 | Error | Erro segue UX-COPY-001 (o que houve + o que fazer) e mantém o que o usuário já preencheu. Desdobramento de UX-CORE-004 e UX-CORE-010. | Provocar erro: mensagem acionável e dados preservados. | MUST |
| UX-STATE-004 | Success | Sucesso é confirmado de forma inequívoca e persistente, com o resultado consultável (UX-DATA-004). Desdobramento de UX-CORE-002 e UX-CORE-007. | Após concluir, a confirmação e o resultado continuam visíveis/consultáveis. | MUST |
| UX-STATE-005 | Partial Data | Lote com sucesso parcial mostra as duas partes, conforme UX-INT-003. Desdobramento de UX-CORE-010. | Lote misto exibe contagem de sucesso e de falha com motivo. | MUST |
| UX-STATE-006 | Permission Denied | Quem não tem permissão vê a ação desabilitada com o motivo ("Só o Emissor pode emitir"), não a ação escondida nem um erro depois do clique. | Logar com perfil sem permissão: ação visível, desabilitada, com motivo. | MUST |
| UX-STATE-007 | Disabled | Toda ação desabilitada informa o motivo (mesmo critério de UX-STATE-006). | Passar o mouse ou focar a ação desabilitada mostra o motivo. | MUST |

## Formulários e entrada de dados

Sem regra própria nesta versão; valem UX-CORE-004, UX-STATE-003 e UX-DATA-001 para campos de valor e documento.

## Tabelas, dashboards e dados

| ID | Regra | Como verificar | Severidade-base | Estado |
|---|---|---|---|---|
| UX-DATA-001 | Valores em formato brasileiro (R$ 1.234,56), alinhados à direita; CNPJ e CPF sempre com máscara. | Conferir colunas e campos de valor e documento. | MUST | Active |
| UX-DATA-002 | Status aparece com texto e cor, nunca só cor (ex.: "EMITIDA" em verde, "ERRO" em vermelho). | Em escala de cinza, todo status continua identificável pelo texto. | MUST | Active |
| UX-DATA-003 | Toda lista tem busca, filtro por status e ordenação por coluna. | Conferir os três controles em cada lista. | SHOULD | Active |
| UX-DATA-004 | Item processado nunca some da lista; o resultado (sucesso ou erro) fica gravado e consultável. | Após processar, recarregar a tela ou sair e voltar mantém cada item com seu resultado. | MUST | Active |

## Conteúdo, tom de voz e microcopy

| ID | Regra | Como verificar | Severidade-base | Estado |
|---|---|---|---|---|
| UX-COPY-001 | Mensagem de erro diz o que houve e o que fazer, sem código técnico solto (ex.: "CNPJ do tomador inválido — corrija e reenvie"). | Toda mensagem de erro tem as duas partes; código técnico, se existir, fica em detalhe secundário. | MUST | Active |
| UX-COPY-002 | Tom sério e direto: sem emoji, exclamação ou gíria; botões com verbo de ação (Emitir, Aprovar, Baixar). | Revisar textos da tela e rótulos de botões. | SHOULD | Active |

## Acessibilidade

| ID | Regra | Como verificar | Severidade-base | Estado |
|---|---|---|---|---|
| UX-A11Y-001 | Texto e ícones informativos atendem contraste mínimo de 4,5:1 (texto normal) e 3:1 (texto grande e componentes), nos dois modos. Desdobramento de UX-CORE-005 e UX-VIS-001. | Medir contraste das cores usadas em claro e escuro. | MUST | Active |
| UX-A11Y-002 | Fluxo completo por teclado com foco visível. Desdobramento de UX-CORE-005; necessário também para UX-INT-004. | Concluir a tarefa principal só com teclado; o foco é sempre visível. | MUST | Active |

## Responsividade

| ID | Regra | Como verificar | Severidade-base | Estado |
|---|---|---|---|---|
| UX-RESP-001 | Feito para computador a partir de 1280 px de largura; em telas menores e no celular o sistema abre sem quebrar, sem exigência de conforto. | Conferir a 1280 px (tarefa completa) e num celular (abre, sem quebra de layout). | SHOULD | Active |

## Movimento e microinterações

Não definido nesta versão (não disponível). Valem UX-CORE-007 e UX-CORE-009.

## Gamificação

Não definido nesta versão (não disponível). Valem UX-CORE-009 e UX-COPY-002.

## Antipadrões proibidos

Não há lista própria nesta versão; vale UX-CORE-009.

## Critérios globais de qualidade

- Nenhuma ação que gera obrigação acontece sem confirmação com quantidade, valor e prestadores (UX-INT-001).
- Nenhum envio duplicado por clique duplo (UX-INT-002).
- Nenhum resultado de processamento se perde (UX-DATA-004).
- Toda tela é conferida em modo claro e escuro (UX-VIS-004) e com contraste medido (UX-A11Y-001).
- Os dez princípios universais são piso; regras deste padrão podem endurecê-los, nunca afrouxá-los.

## Exceções aceitas

| Regra | Exceção | Motivo | Responsável | Data | Revisar em |
|---|---|---|---|---|---|
| — | Nenhuma | — | — | — | — |

## Governança

- Responsável único pela aprovação: Carlos Júnior.
- A `ux-review` pode sugerir mudanças, mas não altera este arquivo automaticamente.
- Toda mudança relevante exige aprovação explícita do responsável e gera versão nova: regra nova ou SHOULD/COULD alterada sobe o número do meio (1.0.0 → 1.1.0); mudar o sentido, endurecer, afrouxar ou descontinuar uma regra MUST sobe o primeiro número (→ 2.0.0); correção de texto sem mudança de sentido sobe o último (→ 1.0.1).
- A versão oficial fica no `corehub-assets`, pasta `ux/`. A mudança é feita lá primeiro; as cópias nos projetos são atualizadas a partir dela e indicam no topo a versão de origem.
- IDs não são reutilizados para significados diferentes.
- Regras descontinuadas permanecem rastreáveis no histórico.

## Histórico de revisões

| Versão | Data | Responsável | Mudanças |
|---|---|---|---|
| 1.0.0 | 2026-12-09 | Carlos Júnior | Criação inicial: 10 princípios universais, 20 regras aprovadas na entrevista e desdobramentos de estados e acessibilidade (UX-STATE-003, 004, 005, 007; UX-A11Y-001, 002) e tokens de cor (UX-VIS-010 a 012) |
