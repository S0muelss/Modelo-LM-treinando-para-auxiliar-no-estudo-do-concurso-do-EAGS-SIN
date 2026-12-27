# Segundo Cérebro com IA: EAGS SIN (Informática)

Caderno no Gemini Notebook (antigo NotebookLM) para auxiliar os estudos de candidatos ao EAGS, especialidade SIN. O modelo não foi treinado por mim: ele responde consultando as fontes adicionadas ao caderno e mostra as citações.

## Tema e objetivo

**Tema:** preparação para o EAGS, especialidade SIN.

**Objetivo:** analisar fontes selecionadas para gerar materiais de estudo e validar informações sobre o conteúdo do edital.

## Fontes

| Fonte | Formato | Por que confio |
|---|---|---|
| Provas e gabaritos anteriores do EAGS | PDF | Mostram como os assuntos já foram cobrados. |
| Edital do EAGS: listagem do conteúdo programático | PDF | Documento oficial do exame, que define o que pode ser cobrado. |
| Apostilas de informática SIN Senhor | PDF | Material voltado à especialidade SIN, com arquitetura de computadores, sistemas operacionais, Linux, segurança da informação, redes, Java e PHP. |
| Fernando Pestana, *A Gramática para Concursos Públicos* | PDF | Autor reconhecido no ensino de Português para concursos; obra dedicada a esse público. |
| Lei nº 13.709/2018 (LGPD) | Texto de lei | Texto oficial: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm |

## Diretriz de comportamento

> Comporte-se como um analista especializado na preparação para o EAGS SIN. Analise as fontes para gerar conteúdo de estudo ou validar informações. Cite de onde veio cada resposta. Se a informação não estiver nas fontes, diga isso claramente. Se houver divergência entre fontes, aponte-a.

## Perguntas e respostas

### 1. Quais são os pontos principais da LGPD que um candidato deve revisar?

**Resposta:** para as provas do EAGS/EEAR, o estudo da Lei nº 13.709/2018 deve focar nas definições, nos papéis dos agentes e nos direitos dos titulares.

- **Dado pessoal:** informação relacionada a pessoa natural identificada ou identificável.
- **Dado pessoal sensível:** dado sobre origem racial ou étnica, convicção religiosa, opinião política, filiação a sindicato ou a organização de caráter religioso, filosófico ou político, saúde ou vida sexual, dado genético ou biométrico.
- **Dado anonimizado:** relativo a titular que não possa ser identificado, considerando meios técnicos razoáveis e disponíveis na ocasião do tratamento.
- **Controlador:** pessoa natural ou jurídica a quem competem as decisões sobre o tratamento.
- **Operador:** pessoa natural ou jurídica que trata os dados em nome do controlador.
- **Encarregado (DPO):** canal de comunicação entre o controlador, os titulares e a ANPD.
- **Princípios:** boa-fé, finalidade, adequação, necessidade, livre acesso, qualidade dos dados, transparência, segurança, prevenção, não discriminação e responsabilização.
- **Direitos do titular:** confirmação da existência de tratamento, acesso, correção, anonimização ou eliminação de dados desnecessários, portabilidade e revogação do consentimento.

**Fontes citadas:** L13709 - Planalto (arts. 3º, 5º, 6º e 18); prova_eags_2026_cod_43.pdf (questão 83); prova_eags_2027_cod_36 (questão 88).

### 2. Quais tópicos de informática do edital as fontes não cobrem bem?

**Resposta:**

1. **Engenharia de Software, UML e Padrões de Projeto (item 2.7.5):** o edital exige diagramas UML (casos de uso e classes), padrões como MVC e Observer e testes de caixa-preta. Há questões sobre UML e MVC nas provas anteriores, mas nenhum e-book teórico dedicado.
2. **Recursos avançados de Java (item 2.7.2.2):** expressões Lambda, Streams, Collectors, Default Methods e manipulação paralela. O e-book de Java foca na introdução à sintaxe e à orientação a objetos básica.
3. **Administração Linux e servidores (item 2.7.3.1):** X Window System, impressão, análise de desempenho, dispositivos seriais e daemons específicos. Os e-books de Linux cobrem processos, permissões, crontab e estrutura de arquivos.

**Fontes citadas:** Texto colado (edital); E-Book-de-Java-sem-senha.pdf; E-book---O-Incrível-Linux-sem-senha.pdf; aeronautica-2019-eear-sargento-da-aeronautica-informatica-prova.pdf (questão 82); gab_of_sin_cod_43.pdf.

### 3. Crie 5 questões sobre Segurança da Informação e LGPD, com gabarito comentado.

**Questão 1.** Segundo o art. 5º da LGPD, a informação relacionada a pessoa natural identificada ou identificável é denominada:

- A) Dado pessoal sensível.
- B) Dado pessoal.
- C) Dado anonimizado.
- D) Relatório de impacto à proteção de dados.

**Gabarito: B.** É a definição do art. 5º, I. O dado sensível trata de temas como origem racial, religião ou saúde, e o anonimizado não permite identificar o titular.

**Questão 2.** Sobre os agentes de tratamento na LGPD, assinale a alternativa correta:

- A) O operador toma todas as decisões sobre o tratamento.
- B) O controlador trata os dados estritamente em nome do titular.
- C) O operador trata os dados pessoais em nome do controlador.
- D) Ao encarregado compete executar o tratamento em substituição ao operador.

**Gabarito: C.** As decisões competem ao controlador, e o operador trata os dados em nome dele (art. 5º, VI, VII e IX).

**Questão 3.** Proteger uma informação contra acesso não autorizado atende ao princípio de:

- A) Integridade.
- B) Disponibilidade.
- C) Confidencialidade.
- D) Não repúdio.

**Gabarito: C.** A integridade protege contra alterações, e a disponibilidade garante o acesso quando necessário.

**Questão 4.** Programas desenvolvidos para executar ações danosas em um computador são classificados como:

- A) Firewalls pessoais.
- B) Códigos maliciosos (*malware*).
- C) Cookies de autenticação.
- D) Servidores proxy.

**Gabarito: B.** *Malwares* são projetados para causar danos ou realizar ações não autorizadas.

**Questão 5.** Julgue como verdadeiro (V) ou falso (F):

- ( ) Os algoritmos criptográficos dividem-se em chave simétrica e chave pública (assimétrica).
- ( ) Os algoritmos simétricos usam chaves diferentes para codificar e decodificar.
- ( ) O RSA é um exemplo clássico de algoritmo de chave pública.

- A) V – F – V
- B) F – V – F
- C) V – V – F
- D) F – F – V

**Gabarito: A.** Algoritmos simétricos usam a mesma chave para cifrar e decifrar.

**Fontes citadas:** L13709 - Planalto (art. 5º); E-Book-Seg.-Info-sem-senha.pdf; prova_eags_2026_cod_43.pdf (questão 83); prova_eags_2027_cod_36 (questão 88); gab_of_sin_cod_43.pdf.

## Materiais gerados

- Slides

## Link do notebook

https://notebooklm.link.google/5sPLZ0EesIv2
