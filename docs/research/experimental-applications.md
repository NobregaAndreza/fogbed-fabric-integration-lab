# Aplicações experimentais para a integração entre Hyperledger Fabric e Fogbed

Material de planejamento para investigação e discussão com o orientador do TCC. As propostas, os recortes e os critérios de avaliação são preliminares.

## 1. Objetivos da avaliação

- **Validação funcional do plugin de integração.** Quando a abstração estiver disponível, verificar se ela reproduz a implantação, o ciclo de vida do chaincode, a submissão de transações e a consulta de estado demonstrados pelos scripts do laboratório.
- **Comportamento do Fabric em computação em névoa.** Medir como restrições de rede e de processamento, posicionamento e falhas afetam a confirmação de transações e a disponibilidade.
- **Prototipação distribuída.** Demonstrar como distribuir aquisição de dados, processamento local e registro compartilhado entre borda, névoa e nuvem em um caso de uso delimitado.
- **Reprodutibilidade.** Descrever versões, topologias, cargas, sementes, procedimentos e critérios de sucesso para permitir a repetição e a comparação das execuções.

## 2. Aplicações experimentais propostas

As arquiteturas abaixo são opções de pesquisa. Para cada aplicação, vale identificar quais organizações precisam compartilhar o estado e comparar o custo do registro no Fabric com uma alternativa de armazenamento centralizado, quando essa comparação responder à pergunta do experimento.

### Nível 1 — Validação básica

#### Asset Transfer Basic

- **Problema e objetivo.** Verificar de ponta a ponta se a integração consegue criar e ler um ativo no canal `mychannel`. Usar `CreateAsset` e `ReadAsset` como referência funcional e considerar transferência de titularidade como extensão.
- **Arquitetura e justificativa.** Um cliente na borda representa o produtor de transações, o peer e o runtime ficam inicialmente na névoa e o orderer pode ser mantido na mesma região emulada ou deslocado para a nuvem. A névoa permite variar o caminho de acesso ao Fabric, que fornece o estado e a confirmação verificáveis.
- **Fabric.** Reutilizar o chaincode Go `basic`, o lifecycle, MSP/TLS, canal, endosso, commit e consulta ao estado atual.
- **Experimentos e métricas.** Repetir criação e leitura em implantações independentes. Comparar a execução pelos scripts com a futura abstração usando a mesma configuração. Medir tempo de implantação, latência de commit, tempo de consulta e proporção de transações válidas.
- **Complexidade baixa.** A referência já existe no ambiente local. A repetição em outro checkout depende da disponibilidade do chaincode, das imagens e dos artefatos de build. A comparação pelo plugin depende de sua implementação.

### Nível 2 — Aplicações intermediárias

#### Monitoramento distribuído de sensores IoT

- **Problema e objetivo.** Operadores de locais distintos precisam verificar alertas derivados de fluxos volumosos. Registrar resumos por janela e alertas associados a cada sensor.
- **Arquitetura e justificativa.** Sensores simulados na borda enviam leituras a gateways na névoa, que filtram, agregam e enfileiram dados durante interrupções. A nuvem pode guardar séries brutas. O Fabric oferece um histórico compartilhado de alertas, resumos e hashes entre operadores, com menos escritas quando há agregação local.
- **Fabric.** Chaincode para registrar resumos com identificador único, controle de acesso por identidade da organização e eventos após commit para consumidores de alertas.
- **Experimentos e métricas.** Variar número de sensores, frequência e tamanho da janela. Comparar registro por leitura e por lote usando bytes no enlace, latência de alerta, commits válidos por segundo e duplicatas após reconexão.
- **Complexidade média.** Exige gerador de carga, sincronização das janelas e política de reenvio. A integridade conferida por hash depende da disponibilidade do dado original e da confiança na origem.

#### Registro de eventos industriais

- **Problema e objetivo.** Equipamentos, operação e manutenção produzem registros dispersos sobre paradas e intervenções. Construir um histórico verificável por equipamento.
- **Arquitetura e justificativa.** Máquinas simuladas geram eventos na borda. Na névoa, um coletor normaliza, deduplica e armazena eventos temporariamente. A nuvem mantém anexos e relatórios. O Fabric oferece trilha compartilhada entre fábrica e prestador, enquanto a coleta local continua durante interrupções do enlace externo.
- **Fabric.** Identidades por organização, chaincode de transições de estado, endosso bilateral para encerrar intervenções e eventos de chaincode.
- **Experimentos e métricas.** Injetar rajadas, atrasos e duplicatas. Medir tempo entre ocorrência e commit, capacidade de absorver rajadas, pendências após reconexão e completude do histórico.
- **Complexidade média.** Exige distinguir horário informado pela fonte, chegada ao coletor e ordem de commit, além de acordar quais intervenções pedem endosso bilateral.

#### Monitoramento de cadeia de frio

- **Problema e objetivo.** Embarcadores e transportadores precisam reconstruir excursões de temperatura e atribuir custódia em cada trecho. Registrar transferências e evidências de exposição fora da faixa.
- **Arquitetura e justificativa.** Sensores em caixas ou veículos coletam leituras na borda. Gateways na névoa detectam desvios e guardam dados durante o transporte. A nuvem mantém séries detalhadas e relatórios. O Fabric liga evidências e mudanças de custódia em um histórico comum às organizações.
- **Fabric.** Ativos por lote, chaincode com transferências de custódia, endosso de remetente e destinatário e, se necessário, coleções de dados privados para detalhes comerciais.
- **Experimentos e métricas.** Simular excursões, perda de enlace e troca de custódia. Medir tempo até alerta local, tempo até evidência confirmada, recuperação do backlog e associação correta entre leitura e lote.
- **Complexidade média a alta.** Calibração, relógios, vinculação do sensor e condições contratuais afetam a interpretação. A simulação permite verificar o fluxo com eventos de referência conhecidos.

### Nível 3 — Aplicações avançadas

#### Comercialização descentralizada de energia

- **Problema e objetivo.** Produtores e consumidores de uma comunidade energética precisam conciliar ofertas, reservas e medições sem depender de um registro mantido por apenas uma das partes. O recorte inicial é um mercado simulado com energia negociada em janelas fixas, ofertas de quantidade e preço, aceite bilateral e liquidação contábil simulada.
- **Arquitetura e justificativa.** Na borda, medidores simulados geram produção e consumo. Na névoa, gateways agregam medições por janela e um serviço pode propor combinações de compra e venda com dados disponíveis localmente. Peers de produtores e consumidores podem ficar próximos desses gateways, com orderers posicionados conforme o cenário. Na nuvem, séries brutas, geração de perfis e análises históricas ficam fora da cadeia. A névoa reduz o tráfego bruto e permite enfileirar operações durante desconexões. O Fabric registra compromissos e reconcilia o histórico entre organizações.
- **Fluxo e regras.** Começar com dois participantes institucionais e aceite explícito de uma oferta. Registrar saldo disponível por janela, reservar a quantidade num único fluxo transacional e referenciar medições agregadas para liquidar ou marcar divergência. Usar unidades inteiras e regras determinísticas de arredondamento. Operações repetidas precisam de identificadores idempotentes. Em uma partição, o gateway guarda propostas pendentes e só informa reserva efetiva após commit válido.
- **Fabric.** MSPs para separar participantes, chaincode para elegibilidade e estados da negociação, endosso bilateral no aceite ou na liquidação, eventos para confirmação e coleções privadas se preço e volume exigirem acesso restrito. A validação de concorrência do Fabric pode invalidar aceites conflitantes sobre a mesma oferta. O cliente deve consultar o estado, recalcular o aceite e aplicar a política de retry acordada.
- **Experimentos e métricas.** Comparar ordem de chegada e acessos concorrentes à mesma oferta, mantendo a taxa submetida registrada. Verificar que o total aceito cabe no volume disponível. Variar endosso, posição dos peers e conectividade durante o fechamento da janela. Medir p95 de aceite e liquidação, negociações válidas por segundo, invalidações por conflito, retries, pendências e tempo de reconciliação. Comparar o custo do histórico compartilhado com um serviço centralizado que aplique as mesmas regras.
- **Complexidade alta.** Exige topologia multi-organização, definição da fonte confiável de medição e tratamento de divergências ou medições tardias. O ledger documenta os compromissos e as declarações recebidas. Fluxo físico de energia, tarifas reais, pagamento e enquadramento regulatório ficam para discussão de escopo.

#### Manutenção preditiva industrial com IA, névoa e blockchain

- **Problema e objetivo.** Equipes de operação e manutenção precisam detectar degradação sob restrições de comunicação e reconstruir quais dados e modelos embasaram um alerta. O recorte inicial é uma família de equipamentos, uma modalidade de sinal, como vibração, e uma tarefa de detecção de anomalias. Previsão de falhas com antecedência mensurável depende de rótulos e histórico adequados.
- **Arquitetura e justificativa.** A borda gera ou reproduz sinais com marcas de tempo. A névoa extrai características por janela, executa inferência e sinaliza localmente, com fila para submissão posterior. A nuvem armazena dados brutos e artefatos, treina e versiona modelos e pode servir como posicionamento alternativo da inferência. O Fabric registra versão do modelo, referência e hash da evidência, alerta e confirmação de intervenção para auditoria entre as partes.
- **Fluxo e regras.** Começar com limiar simples e um modelo leve para comparar qualidade e custo. Fixar o pré-processamento e a versão do modelo por rodada. Separar treino e teste por tempo ou equipamento para reduzir vazamento entre janelas correlacionadas. Cada alerta recebe identificador, instante, equipamento, pontuação e referência externa. O chaincode controla autorização, duplicidade e transições de estado. A inferência roda em serviço separado, mantendo o endosso dependente apenas de entradas e regras determinísticas.
- **Fabric.** MSPs para fábrica e mantenedor, chaincode para registrar modelos e alertas, política de endosso acordada para aprovação de versões ou encerramento de intervenções e eventos de commit para assinantes. Dados sensíveis e artefatos ficam em armazenamento com acesso controlado. A verificação de hash associa o registro a uma versão recuperada do artefato.
- **Experimentos e métricas.** Comparar inferência na névoa e na nuvem com os mesmos sinais, modelo e limiar. Variar largura de banda, CPU e indisponibilidade do Fabric. Separar latência da coleta ao alerta local, latência de inferência e tempo até commit. Medir tráfego, CPU, memória, backlog e tempo de sincronização. Com rótulos, medir precisão, revocação e falsos alertas por período, além da antecedência quando houver falhas datadas. Comparar alerta local com e sem registro no Fabric para estimar o custo de auditoria.
- **Complexidade alta.** Qualidade dos rótulos, deriva, disponibilidade dos artefatos e viés em sinais sintéticos limitam a validade. Discutir se o TCC deve avaliar a integração com um modelo fixo ou também a qualidade do modelo. Manter decisões de atuação física fora do protótipo inicial.

#### Rastreabilidade de medicamentos

- **Problema e objetivo.** Fabricantes, distribuidores e pontos de dispensação precisam reconstruir a cadeia de custódia e localizar lotes sujeitos a recolhimento.
- **Arquitetura e justificativa.** Leitores de códigos na borda registram movimentações. Gateways na névoa validam formato e enfileiram leituras. Na nuvem ficam documentos e análises. O Fabric vincula transferências e recolhimentos a um histórico compartilhado pelas organizações.
- **Fabric.** Ativos por lote, identidade por organização, endosso entre remetente e destinatário e eventos de recolhimento.
- **Experimentos e métricas.** Simular registros duplicados, transferência sem autorização e recolhimento com unidades desconectadas. Medir rejeições esperadas, completude da cadeia, tempo de propagação de avisos e de reconciliação.
- **Complexidade alta.** Definir granularidade e tratar reembalagem e separação de lotes. O vínculo físico com o código é uma premissa. Usar registros simulados de lotes, sem dados de pacientes.

#### Compartilhamento descentralizado de dados IoT

- **Problema e objetivo.** Organizações querem publicar conjuntos de dados e conceder acesso verificável, com histórico de permissões.
- **Arquitetura e justificativa.** Dispositivos produzem dados na borda. Um serviço na névoa agrega e aplica autorizações de acesso. A nuvem pode manter objetos volumosos. O Fabric mantém catálogo, hashes e permissões compartilhadas. O serviço que entrega o objeto verifica a permissão e define a validade do cache durante desconexões.
- **Fabric.** MSPs, chaincode para concessão e revogação, eventos de atualização e coleções privadas para metadados que demandem acesso restrito.
- **Experimentos e métricas.** Testar distribuição de permissões, revogação e cache defasado. Medir latência de autorização e acesso, tempo de propagação de revogação e respostas indevidas sob falha.
- **Complexidade alta.** Exige sincronizar política e execução fora da cadeia. Revogar acessos futuros e lidar com cópias já entregues são problemas distintos.

#### Gerenciamento de identidades de dispositivos IoT

- **Problema e objetivo.** Operadores precisam saber quais dispositivos estão cadastrados, a quem pertencem e quando sua autorização mudou.
- **Arquitetura e justificativa.** Dispositivos na borda apresentam credenciais aos gateways na névoa. Os gateways checam chaves e permissões e replicam alterações quando há conectividade. A nuvem pode hospedar a gestão de credenciais. O Fabric audita mudanças no cadastro compartilhado entre operadores.
- **Fabric.** MSPs para operadores e clientes Fabric, chaincode para associar identificadores de dispositivo a titulares e versões de credenciais, endosso na transferência de propriedade e eventos de revogação. Fabric CA é candidata para identidades Fabric se o cenário exigir emissão dinâmica.
- **Experimentos e métricas.** Simular cadastro, rotação e revogação em múltiplos gateways. Medir latência de autenticação, tempo de convergência e tentativas aceitas com cache desatualizado.
- **Complexidade alta.** A vinculação inicial, o armazenamento de chaves, a política offline e a separação entre credenciais de dispositivos e de clientes Fabric precisam ser definidos.

#### Gerenciamento de redes veiculares

- **Problema e objetivo.** Unidades viárias de operadores distintos precisam conciliar notificações registradas por veículos em movimento. Delimitar o protótipo a avisos de interdição e sua confirmação administrativa.
- **Arquitetura e justificativa.** Veículos simulados geram notificações na borda. Unidades nas vias deduplicam e distribuem avisos na névoa. A nuvem agrega o histórico. O Fabric compartilha o registro de confirmações entre operadores e a distribuição local atende a notificações durante a mobilidade.
- **Fabric.** Identidades dos operadores de vias, chaincode de registro e encerramento de ocorrências, endosso por autoridades responsáveis e eventos para replicar mudanças.
- **Experimentos e métricas.** Emular troca de gateway, enlaces intermitentes e notificações repetidas. Medir latência de alerta local, tempo até commit, perdas, duplicatas e recuperação da fila.
- **Complexidade alta.** Modelar mobilidade, pseudônimos e confiança na origem. Limitar o ledger ao registro administrativo, mantendo decisões de condução fora do caminho transacional.

#### Aplicações para cidades inteligentes

- **Problema e objetivo.** Órgãos e concessionárias precisam conciliar ocorrências e serviços. Um recorte possível é acompanhar abertura, atribuição e encerramento de chamados de iluminação pública.
- **Arquitetura e justificativa.** Sensores e terminais simulados geram chamados na borda. Gateways de bairro filtram e consolidam duplicatas na névoa. A nuvem hospeda relatórios e armazenamento de anexos. O Fabric mantém o estado compartilhado entre prefeitura e prestadores.
- **Fabric.** Ativos por chamado, identidades por organização, regras de transição, endosso conjunto no fechamento e eventos para atualizar sistemas de acompanhamento.
- **Experimentos e métricas.** Variar quantidade de bairros, rajadas de ocorrências e conectividade. Medir latência de abertura e fechamento, throughput, tempo de sincronização e consistência do estado observado.
- **Complexidade alta.** O cenário depende de regras claras de responsabilidade, minimização de dados e um recorte específico de serviço para evitar que a integração de sistemas domine o estudo.

## 3. Cenários experimentais

Usar o Asset Transfer Basic como referência funcional, com carga, estado inicial e janela de medição definidos. Alterar um fator por vez nas primeiras rodadas. Combinar fatores depois para testar hipóteses específicas, como o efeito de endosso entre organizações sob alta latência.

| Fator | Variação proposta e controle |
| --- | --- |
| Latência | Comparar um enlace de referência com níveis crescentes de atraso. Medir RTT do caminho efetivamente usado pelo cliente, peer e orderer. |
| Largura de banda | Limitar separadamente borda–névoa e névoa–nuvem. Preservar o tamanho e a taxa de mensagens entre rodadas comparáveis. |
| Recursos computacionais | Aplicar limites de CPU e memória por serviço, registrando também o uso e a contenção no host. |
| Posicionamento | Aproximar ou afastar cliente, gateway, peer, orderer e processamento de aplicação. Mapear também a rede usada pelo runtime de chaincode. |
| Escala | Aumentar dispositivos e concorrência. Variar à parte a taxa agregada para distinguir custo por dispositivo de saturação pela carga. |
| Endosso | Comparar políticas de uma e de múltiplas organizações numa topologia que comporte ambas. Registrar endossadores efetivamente contatados. |
| Falhas | Injetar queda de peer, orderer ou enlace, registrar o instante e restaurar o componente. Separar perda do orderer único da perda de um nó em topologia Raft com quórum preservado. |

**Métricas e coleta**

- **Latência de transação.** Medir da submissão pelo cliente à confirmação de commit válido, com mediana, p95 e p99 quando houver amostra suficiente. Reportar consultas, timeouts e invalidações separadamente.
- **Throughput.** Contar commits válidos por segundo na janela de regime estável. Apresentar também a taxa oferecida, recusas e retries.
- **CPU e memória.** Registrar CPU média e de pico e memória em uso e de pico por componente, inclusive cliente, runtime do chaincode e inferência quando aplicável. Informar limites e intervalo de coleta.
- **Disponibilidade e recuperação.** Medir a proporção de solicitações concluídas dentro do prazo definido em cada fase de falha. Distinguir leitura, escrita confirmada e operação local. Medir tempo até retomar o atendimento e esvaziar a fila.
- **Tempo de implantação.** Definir o intervalo da inicialização da topologia até a primeira transação válida. Cronometrar geração de material, canal e lifecycle separadamente. Distinguir execução fria e reutilização de imagens ou cache.

Repetir rodadas com ordem e sementes registradas. Preservar versões, configuração de topologia, políticas, taxa de carga, limites de recursos, logs e dados brutos. Usar relógio monotônico para durações no cliente e verificar sincronização quando a medição atravessar processos. Confirmar que a restrição aplicada afeta o tráfego de interesse. Os containers compartilham um host no laboratório, o que limita extrapolações para infraestrutura física distribuída.

## 4. Tecnologias candidatas

| Tecnologia | Compatibilidade e papel proposto |
| --- | --- |
| Python | Python 3 já orquestra os labs. Pode gerar carga, reproduzir sinais e processar resultados. Registrar a versão efetiva do interpretador e fixar versões de novas bibliotecas se adotadas. |
| Fogbed | Já integra a pilha local com Containernet e Docker. Registrar revisão e ambiente do checkout instalado. Verificar o caminho real dos pacotes antes de usar parâmetros de enlace como variável experimental. |
| Hyperledger Fabric | O Lab07 usa imagens peer, orderer, ccenv e baseos **2.5.16**, com binários da série 2.5. O chaincode `basic` usa Go e o Lab07 documenta Go ≥ 1.23 no host. Priorizar a mesma base na reprodução e verificar versões efetivas dos binários e do builder. |
| Java para chaincodes | O Fabric suporta Java, mas o Lab07 documenta o build Go. Para uma prova separada, validar empacotamento, toolchain JDK, build, imagem/runtime e comunicação com o peer antes de considerar um contrato de domínio. [Documentação de chaincodes do Fabric 2.5](https://hyperledger-fabric.readthedocs.io/en/release-2.5/deploy_chaincode.html) |
| Node.js com Fabric Gateway | O serviço Gateway do peer está disponível na série 2.5. Um cliente Node.js com `@hyperledger/fabric-gateway` é candidato para carga e confirmação de commit. Verificar a versão do Node exigida pelo pacote escolhido, a identidade e o certificado TLS, os endpoints alcançáveis e a resolução de nomes a partir do namespace do cliente. [Peers e Gateway no Fabric 2.5](https://hyperledger-fabric.readthedocs.io/en/release-2.5/peers/peers.html) |
| React | Opcional para demonstração dos fluxos. Pode consumir uma API da aplicação, com as credenciais Fabric mantidas no serviço. A interface web não é necessária para as medições iniciais. |
| Hyperledger Caliper | O conector 0.7.1 documenta binding com Fabric Gateway a partir do Fabric 2.4. A base 2.5.16 é candidata, sujeita a teste de alcance, descoberta e identidade. Esse binding não suporta mTLS nem seleção direta de peers. Começar com uma carga mínima e validar se as métricas disponíveis atendem ao desenho. [Conector Fabric do Caliper 0.7.1](https://hyperledger-caliper.github.io/caliper/0.7.1/connectors/fabric-config/) |
| Prometheus e Grafana | Candidatos para coleta e visualização. O serviço de operações do Fabric 2.5 pode expor métricas para Prometheus. Validar acesso, TLS e impacto do scraping. Complementar com métricas de containers para CPU e memória. Grafana é opcional para visualizar séries coletadas. [Serviço de operações do Fabric 2.5](https://hyperledger-fabric.readthedocs.io/en/release-2.5/operations_service.html) |
| Bibliotecas de aprendizado de máquina | NumPy e scikit-learn são candidatos para pré-processamento e modelos leves. Conferir os requisitos de Python e a disponibilidade de pacotes para o ambiente de execução. Considerar PyTorch somente se a pergunta de pesquisa justificar modelos mais pesados. |

## 5. Plano preliminar de investigação

### Funcionalidades existentes

Os labs evoluem de instalação e comunicação no Fogbed a containers Fabric, MSP/TLS, canal e chaincode. O [Lab06](../../Lab06/README.md) documenta a participação de peer e orderer no canal e a validação de entrega de blocos. O [Lab07](../../Lab07/README.md) reutiliza módulos dos Labs 05 e 06 e registra validação manual de empacotamento, instalação, aprovação, commit da definição, registro do runtime e operações `CreateAsset` e `ReadAsset` via CLI. O texto inicial e o resultado final do Experimento 04 registram a conclusão. Trechos anteriores do histórico do Lab07 preservam o estado de bloqueio que precedeu essa validação.

A referência atual tem um peer, um orderer, um canal e material de identidade gerado por scripts. A abstração do plugin é uma etapa futura. O código Go de `basic` está presente no ambiente local inspecionado em `Lab07/chaincodes/basic`, mas esse diretório não está no conjunto de arquivos rastreados. Para repetir em checkout limpo, é preciso documentar como obter a revisão e as dependências descritas no Lab07. O builder padrão usa acesso ao socket Docker do host, e o runtime alcança o peer pelo endereço efetivo na rede Docker. O Lab07 registra a ausência de IPv4 na interface Fogbed do peer durante a investigação. Confirmar alcance e aplicação efetiva de atraso e perda em cada caminho antes de interpretar os resultados.

### Propostas futuras

1. **Reproduzir a referência.** Durante as férias, revisar a origem do chaincode, inventariar versões e rotas, registrar os passos de um checkout limpo e definir critérios de equivalência entre scripts e futuro plugin.
2. **Medir a rede mínima.** Automatizar no futuro a coleta de implantação, escrita e leitura e variar uma condição de rede ou de recurso por rodada. Comparar CLI e Gateway em rodadas próprias caso ambos sejam utilizados, pois o caminho de submissão pode diferir.
3. **Escolher uma aplicação intermediária.** Começar pelo monitoramento de sensores ou pelo registro de eventos industriais, incluindo agregação, reconexão e uma comparação simples com armazenamento externo. Adicionar uma segunda organização se a pergunta exigir governança compartilhada.
4. **Recortar uma aplicação avançada.** Discutir com o orientador se o TCC deve priorizar negociação bilateral de energia simulada ou inferência local com auditoria industrial. Para energia, começar por uma janela e duas organizações. Para manutenção, começar por um sinal e um modelo fixo. Reservar as demais propostas como alternativas de investigação.
5. **Consolidar evidências.** Reexecutar os cenários selecionados com versões fixadas, documentar limitações da emulação e publicar procedimentos, configurações e dados adequados para reprodução.

### Hipóteses a investigar

- Aproximar o cliente e o gateway pode reduzir a latência percebida. O efeito sobre commit depende também dos enlaces até endossadores e orderers.
- Agregar na névoa pode reduzir tráfego e transações, ao custo de esperar a janela fechar e de manter dados de origem disponíveis para auditoria.
- Exigir endosso de mais organizações pode aumentar a latência e reduzir a disponibilidade de escrita quando um endossador obrigatório fica indisponível.
- Na negociação de energia, maior concorrência sobre uma mesma oferta pode elevar invalidações e retries. Testar separadamente a taxa total de submissão e a concentração de acessos na mesma chave.
- Na manutenção preditiva, inferência local pode sustentar o alerta durante falhas da rede Fabric. A fila de auditoria e os recursos da névoa determinam o atraso até o commit.

### Questões para verificar

- Qual contribuição deve orientar o recorte do TCC entre validação do plugin, caracterização do Fabric em névoa e demonstração de uma aplicação?
- Qual topologia mínima e quais comparações são suficientes para sustentar essa contribuição? Quando múltiplas organizações e orderers são necessários?
- Qual aplicação avançada cabe no prazo e quais dados simulados ou públicos podem fundamentar seus experimentos? Na manutenção, a qualidade preditiva faz parte da avaliação?
- Quais condições, métricas e critérios de sucesso devem ser acordados antes da coleta? Que limitações do host único e dos caminhos fora da emulação são aceitáveis?
