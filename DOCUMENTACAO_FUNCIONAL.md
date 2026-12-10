# DOCUMENTAÇÃO FUNCIONAL DO SISTEMA
## Rally do JubãoFe Autoclube

---

## 1. VISÃO GERAL DO SISTEMA

O sistema é um site institucional e de gestão de eventos para o JubãoFe Autoclube, uma organização dedicada ao Rally e esportes off-road. O site serve como plataforma central para divulgação de eventos, inscrições em competições, compartilhamento de conteúdo (fotos, vídeos e notícias) e gestão administrativa das atividades do clube.

**Propósito Principal:**
- Divulgar eventos de rally e competições automobilísticas
- Permitir inscrições online em eventos
- Compartilhar conteúdo relacionado ao rally (notícias, fotos, vídeos)
- Gerenciar inscrições e conteúdo através de área administrativa

---

## 2. TIPOS DE USUÁRIOS

### 2.1 Visitante (Público Geral)
**Responsabilidades:**
- Visualizar informações sobre o clube
- Consultar calendário de eventos
- Acessar galeria de fotos
- Ler notícias
- Assistir vídeos do canal no Youtube
- Realizar inscrições em eventos
- Baixar arquivos disponíveis

### 2.2 Administrador
**Responsabilidades:**
- Gerenciar notícias (criar, editar, excluir)
- Gerenciar arquivos para download
- Visualizar e consultar inscrições recebidas
- Acessar área administrativa protegida

---

## 3. MÓDULOS OU ÁREAS DO SISTEMA

### 3.1 Área Pública
- Página Inicial
- Portal de Notícias
- Galeria de Fotos (Álbuns)
- Calendário de Eventos
- Inscrições
- Downloads
- Quem Somos
- Login

### 3.2 Área Administrativa
- Painel Administrativo
- Gerenciar Notícias
- Gerenciar Arquivos
- Gerenciar Inscrições

---

## 4. DESCRIÇÃO DETALHADA DOS MÓDULOS

### 4.1 PÁGINA INICIAL

#### Descrição Geral
A página inicial é a porta de entrada do site, apresentando as principais informações sobre o evento em destaque, últimas notícias e vídeos recentes.

#### Funcionalidades
- Visualização de banner rotativo com imagens de eventos
- Destaque para evento com inscrições abertas
- Botão de acesso rápido para inscrição
- Exibição das últimas notícias publicadas
- Exibição de vídeos recentes do canal no Youtube
- Menu de navegação principal
- Informações de contato no rodapé

#### Ações do Usuário
- Navegar entre slides de imagens
- Clicar para se inscrever no evento em destaque
- Acessar notícias completas
- Assistir vídeos
- Navegar para outras seções do site

#### Informações Exibidas
- Nome do evento em destaque
- Categorias disponíveis (GRADUADO, TURISMO, NOVATOS 4x4, NOVATOS 4x2)
- Data do evento
- Local do evento
- Link para inscrição
- Logotipos de parceiros (CBA, FAUGO)

---

### 4.2 INSCRIÇÕES

#### 4.2.1 Tela de Eventos Disponíveis

##### Descrição Geral
Lista todos os eventos disponíveis para inscrição, permitindo que o usuário escolha em qual deseja se inscrever.

##### Funcionalidades
- Listar eventos abertos para inscrição
- Filtrar eventos por mês
- Visualizar detalhes resumidos de cada evento

##### Ações do Usuário
- Filtrar eventos por mês específico
- Visualizar todos os eventos
- Selecionar um evento para iniciar inscrição

##### Informações Exibidas por Evento
- Nome do evento
- Data de realização
- Local
- Descrição breve

#### 4.2.2 Tela de Formulário de Inscrição

##### Descrição Geral
Formulário completo e detalhado para inscrição em eventos de rally, coletando informações da equipe, participantes e veículo.

##### Funcionalidades
- Formulário em múltiplas etapas (slides)
- Validação de dados em tempo real
- Cálculo automático de valores baseado na quantidade de participantes
- Geração de ficha de inscrição em PDF
- Envio de confirmação por email

##### Etapas do Formulário

**ETAPA 1 - Dados da Equipe e Veículo:**

Campos da Equipe:
- Categoria (GRADUADO, TURISMO, NOVATO)
- Número de participantes (2, 3 ou 4)
- Nome da equipe

Campos do Veículo:
- Marca
- Modelo
- Ano
- Tração (4x4 ou 4x2)
- Placa
- Cor

Termo de Responsabilidade:
- Texto completo do termo
- Checkbox de aceite do piloto
- Checkbox de aceite do navegador
- Checkbox de aceite do auxiliar 1 (se aplicável)
- Checkbox de aceite do auxiliar 2 (se aplicável)

**ETAPA 2 - Dados do Piloto:**

Campos Pessoais:
- Nome completo
- CPF
- RG
- Data de nascimento
- Nacionalidade
- Estado civil (SOLTEIRO, CASADO, DIVORCIADO, VIÚVO)
- Sexo (MASCULINO, FEMININO)

Campos de Contato:
- Email
- Número de telefone

Documentação:
- CNH (número)
- Categoria da CNH (A, B, C, D, E)
- Cédula CBA (opcional)

Informações Adicionais:
- Tipo sanguíneo
- Tamanho de camisa
- Naturalidade

Endereço:
- CEP
- Rua
- Número
- Bairro
- Quadra
- Lote
- Cidade
- Estado

**ETAPA 3 - Dados do Navegador:**

Mesmos campos do piloto (exceto Cédula CBA, Nacionalidade, Estado Civil, Sexo, CNH e Naturalidade em alguns casos)

**ETAPA 4 - Dados dos Auxiliares (opcional, conforme número de participantes):**

Campos simplificados:
- Nome completo
- CPF
- RG
- Email
- Data de nascimento
- Tamanho de camisa
- Endereço completo (CEP, Rua, Número, Bairro, Quadra, Lote, Cidade, Estado)

**ETAPA 5 - Revisão e Confirmação:**

- Visualização de todos os dados preenchidos
- Informações sobre valores e pagamento
- Opção de gerar PDF da ficha
- Botão de confirmação final

##### Regras de Negócio

**Cálculo de Valores:**
- Valor base: R$ 250,00 por piloto + R$ 250,00 por navegador
- Cada auxiliar adicional: R$ 180,00
- Total para 2 participantes: R$ 500,00
- Total para 3 participantes: R$ 680,00
- Total para 4 participantes: R$ 860,00

**Validações:**
- Todos os campos obrigatórios devem ser preenchidos
- CPF deve ter 14 caracteres (incluindo pontos e hífen)
- Email deve ter formato válido
- Data de nascimento deve ser anterior à data atual
- Termos de responsabilidade devem ser aceitos
- Número de checkboxes de aceite deve corresponder ao número de participantes

**Numeração de Inscrição:**
- Cada inscrição recebe um número único e sequencial por categoria
- O número é gerado automaticamente no momento da confirmação
- Números são independentes para cada categoria

##### Ações do Usuário
- Preencher formulário em etapas
- Navegar entre etapas (avançar/voltar)
- Aceitar termos de responsabilidade
- Visualizar informações sobre valores
- Visualizar dados de pagamento via PIX
- Gerar PDF da ficha de inscrição
- Confirmar e enviar inscrição

##### Informações Exibidas
- Nome e data do evento
- Descrição do evento
- Local (largada e chegada)
- Categorias disponíveis
- Valores por categoria
- Dados para pagamento via PIX (Email e CNPJ)
- Observações importantes

##### Fluxo Pós-Inscrição
- Sistema gera número de inscrição único
- Sistema salva dados da inscrição
- Sistema gera PDF da ficha
- Sistema envia email com dados da inscrição
- Usuário recebe confirmação na tela
- Usuário pode baixar PDF da ficha

---

### 4.3 PORTAL DE NOTÍCIAS

#### Descrição Geral
Área dedicada à exibição de notícias relacionadas ao rally, automobilismo e eventos do clube.

#### Funcionalidades
- Listar notícias em formato de cards
- Paginação de notícias
- Visualização de notícia completa
- Diferenciação entre notícias internas e externas

#### Tipos de Notícia

**Notícias Internas:**
- Criadas e gerenciadas pelo próprio clube
- Armazenadas no sistema
- Conteúdo completo disponível no site

**Notícias Externas:**
- Referências a notícias de fontes externas
- Apenas resumo e link são exibidos
- Ao clicar, usuário é direcionado para fonte original

#### Informações Exibidas por Notícia

**Card de Notícia:**
- Imagem de destaque
- Título
- Data de publicação
- Breve resumo ou subtítulo

**Notícia Completa (Internas):**
- Imagem de destaque
- Título
- Subtítulo
- Data de publicação
- Noticiadores (autores)
- Fonte
- Texto completo (múltiplos parágrafos)

**Notícia Externa:**
- Imagem
- Título
- Data
- Link para fonte externa

#### Ações do Usuário
- Navegar entre páginas de notícias
- Clicar para ler notícia completa
- Acessar links de notícias externas
- Retornar à listagem de notícias

#### Regras de Negócio
- Notícias são exibidas em ordem cronológica decrescente (mais recentes primeiro)
- Paginação mostra quantidade configurável de notícias por página
- Notícias externas abrem em nova aba/janela

---

### 4.4 GALERIA DE FOTOS

#### 4.4.1 Tela de Álbuns

##### Descrição Geral
Lista os álbuns de fotos organizados por ano, permitindo que o usuário escolha qual período deseja visualizar.

##### Funcionalidades
- Listar anos disponíveis
- Exibir miniatura representativa de cada ano
- Navegar para fotos de um ano específico

##### Ações do Usuário
- Selecionar um ano para visualizar fotos
- Navegar pela lista de anos disponíveis

##### Informações Exibidas
- Anos disponíveis
- Imagem representativa de cada ano

#### 4.4.2 Tela de Fotos por Ano

##### Descrição Geral
Exibe todas as fotos de eventos realizados em um ano específico.

##### Funcionalidades
- Visualizar fotos em grade
- Ampliar foto para visualização em tamanho maior
- Navegar entre fotos em modo ampliado

##### Integrações Externas
- Fotos são obtidas de álbum externo (Flickr)
- Usuário pode acessar álbum completo na plataforma externa

##### Ações do Usuário
- Visualizar fotos em miniatura
- Clicar em foto para ampliar
- Navegar entre fotos ampliadas
- Fechar visualização ampliada
- Acessar álbum completo na plataforma externa

##### Informações Exibidas
- Ano selecionado
- Grade de fotos do ano
- Contador de fotos

---

### 4.5 CALENDÁRIO DE EVENTOS

#### Descrição Geral
Apresenta calendário anual com todos os eventos de rally, tanto do JubãoFe quanto de outras organizações.

#### Funcionalidades
- Visualizar eventos em formato de calendário
- Filtrar eventos por mês
- Filtrar eventos por organização
- Visualizar detalhes de cada evento

#### Tipos de Filtro

**Por Mês:**
- Todos os meses
- Mês específico (Janeiro a Dezembro)

**Por Organização:**
- JubãoFe
- Outras organizações (Radical Produções, Transparaná, etc.)

#### Informações Exibidas por Evento
- Nome do evento
- Data de realização
- Local (cidade/estado)
- Organização responsável
- Número da edição (quando aplicável)

#### Ações do Usuário
- Selecionar mês para filtrar
- Selecionar organização para filtrar
- Visualizar detalhes do evento
- Navegar entre meses

#### Regras de Negócio
- Eventos são exibidos em ordem cronológica
- Filtros podem ser combinados
- Eventos passados permanecem visíveis para histórico
- Eventos do JubãoFe são destacados visualmente

---

### 4.6 DOWNLOADS

#### Descrição Geral
Área onde o usuário pode baixar arquivos disponibilizados pelo clube.

#### Funcionalidades
- Listar arquivos disponíveis
- Download de arquivos

#### Tipos de Arquivo
- Documentos
- Regulamentos
- Planilhas
- Mapas de navegação
- Outros arquivos relevantes

#### Informações Exibidas
- Nome do arquivo
- Tipo/extensão do arquivo
- Tamanho (quando aplicável)

#### Ações do Usuário
- Visualizar lista de arquivos
- Clicar para baixar arquivo
- Arquivo é baixado automaticamente

#### Regras de Negócio
- Qualquer visitante pode baixar arquivos
- Não requer autenticação
- Arquivos são armazenados centralmente

---

### 4.7 QUEM SOMOS

#### Descrição Geral
Página institucional que apresenta informações sobre o JubãoFe Autoclube, sua missão, visão e valores.

#### Informações Exibidas
- História do clube
- Missão
- Visão
- Valores
- Objetivos
- Imagens relacionadas ao clube

#### Ações do Usuário
- Ler informações sobre o clube
- Visualizar imagens

---

### 4.8 TERMOS DE USO E POLÍTICA DE PRIVACIDADE

#### Descrição Geral
Páginas legais com informações sobre uso do site e tratamento de dados.

#### 4.8.1 Termos de Uso
- Regras de utilização do site
- Responsabilidades do usuário
- Direitos e limitações

#### 4.8.2 Política de Privacidade
- Como dados são coletados
- Finalidade do uso dos dados
- Direitos do usuário sobre seus dados
- Medidas de segurança

---

### 4.9 LOGIN

#### Descrição Geral
Tela de autenticação para acesso à área administrativa do sistema.

#### Funcionalidades
- Autenticação de usuário administrador
- Redirecionamento para área administrativa após login

#### Campos
- Usuário
- Senha

#### Ações do Usuário
- Digitar credenciais
- Submeter formulário de login
- Ser redirecionado para área administrativa

#### Regras de Negócio
- Apenas usuários cadastrados podem fazer login
- Credenciais incorretas retornam mensagem de erro
- Login bem-sucedido gera token de autenticação
- Token é armazenado em cookie
- Token expira após 24 horas
- Acesso a páginas administrativas sem autenticação redireciona para login

#### Mensagens
- "Usuário ou senha incorreto" - quando credenciais inválidas
- "Esse usuário não existe ou não foi encontrado" - quando usuário não cadastrado
- "Usuário logado com sucesso!" - quando login bem-sucedido

---

## 5. ÁREA ADMINISTRATIVA

### 5.1 PAINEL ADMINISTRATIVO

#### Descrição Geral
Página inicial da área administrativa, apresentando opções de gerenciamento disponíveis.

#### Funcionalidades
- Exibir nome do administrador logado
- Apresentar opções de gerenciamento
- Navegação para diferentes áreas de gestão

#### Opções Disponíveis
- Gerenciar Notícias
- Gerenciar Arquivos
- Gerenciar Inscrições

#### Informações Exibidas
- Mensagem de boas-vindas personalizada com nome do usuário
- Cards com ícones para cada área de gerenciamento

#### Ações do Usuário
- Navegar para área de gerenciamento desejada
- Visualizar seu nome de usuário

#### Regras de Negócio
- Acesso requer autenticação
- Usuário não autenticado é redirecionado para login

---

### 5.2 GERENCIAR NOTÍCIAS

#### Descrição Geral
Interface completa para gerenciamento de notícias do portal, permitindo adicionar, editar e excluir notícias.

#### Funcionalidades Principais
- Adicionar nova notícia
- Editar notícia existente
- Excluir notícia
- Pré-visualizar notícia antes de publicar
- Listar todas as notícias cadastradas

#### 5.2.1 Adicionar Nova Notícia

##### Campos do Formulário

**Informações Básicas:**
- Imagem (URL da imagem de destaque)
- Título
- Link (URL externa, se aplicável)

**Data:**
- Dia (2 dígitos)
- Mês (seleção de Janeiro a Dezembro)
- Ano (4 dígitos)

**Tipo de Fonte:**
- Fonte externa: SIM ou NÃO

**Campos para Notícia Interna (quando Fonte Externa = NÃO):**
- Subtítulo
- Noticiadores (autores)
- Fonte
- Texto (múltiplos parágrafos)

**Campos para Notícia Externa (quando Fonte Externa = SIM):**
- Apenas imagem, título, data e link são necessários

##### Funcionalidades Específicas
- Botão para verificar se imagem carrega corretamente
- Adicionar/remover campos de parágrafo dinamicamente
- Pré-visualização em tempo real
- Validação de campos obrigatórios

##### Ações do Administrador
- Preencher formulário
- Verificar imagem
- Adicionar parágrafos
- Remover parágrafos
- Pré-visualizar notícia
- Salvar notícia
- Cancelar criação

##### Validações
- Imagem é obrigatória
- Título é obrigatório
- Data completa é obrigatória
- Tipo de fonte é obrigatório
- Para notícias internas: subtítulo, noticiadores e pelo menos um parágrafo são obrigatórios
- Para notícias externas: link é obrigatório

##### Pré-visualização
- Mostra exatamente como a notícia aparecerá no portal
- Permite ajustes antes da publicação
- Disponível durante criação e edição

#### 5.2.2 Editar Notícia

##### Funcionalidades
- Carregar dados da notícia selecionada
- Modificar qualquer campo
- Manter mesmo formato do formulário de criação
- Pré-visualizar alterações
- Salvar alterações

##### Ações do Administrador
- Selecionar notícia para editar
- Modificar campos desejados
- Pré-visualizar mudanças
- Confirmar edição
- Cancelar edição

#### 5.2.3 Excluir Notícia

##### Funcionalidades
- Selecionar notícia para exclusão
- Confirmação de exclusão
- Remoção permanente

##### Ações do Administrador
- Selecionar notícia para excluir
- Confirmar exclusão
- Cancelar exclusão

##### Regras de Negócio
- Exclusão é permanente e irreversível
- Sistema solicita confirmação antes de excluir

#### 5.2.4 Listar Notícias

##### Informações Exibidas
- Todas as notícias cadastradas
- Imagem miniatura
- Título
- Data
- Tipo (interna/externa)
- Opções de ação (editar/excluir)

##### Funcionalidades
- Buscar notícia
- Ordenar por data
- Paginação

---

### 5.3 GERENCIAR ARQUIVOS

#### Descrição Geral
Interface para upload e gerenciamento de arquivos disponibilizados para download na área pública.

#### Funcionalidades
- Upload de múltiplos arquivos simultaneamente
- Listar arquivos enviados
- Visualizar informações dos arquivos

#### Upload de Arquivos

##### Ações do Administrador
- Selecionar um ou múltiplos arquivos
- Visualizar arquivos selecionados antes do envio
- Confirmar upload
- Remover arquivo da seleção antes do envio

##### Informações Exibidas
- Nome de cada arquivo selecionado
- Status (pronto para envio)
- Lista de arquivos já enviados

##### Validações
- Pelo menos um arquivo deve ser selecionado
- Sistema aceita múltiplos formatos

##### Fluxo
1. Administrador seleciona arquivos
2. Sistema lista arquivos selecionados
3. Administrador pode remover arquivos da lista
4. Administrador confirma envio
5. Sistema faz upload
6. Sistema confirma sucesso
7. Arquivos ficam disponíveis na área de downloads

#### Regras de Negócio
- Arquivos são armazenados centralmente
- Após upload, ficam imediatamente disponíveis na área pública
- Não há limite definido de tamanho de arquivo
- Aceita diversos formatos

---

### 5.4 GERENCIAR INSCRIÇÕES

#### Descrição Geral
Interface para visualização e consulta de todas as inscrições recebidas nos eventos.

#### Funcionalidades
- Listar todas as inscrições
- Visualizar detalhes completos de cada inscrição
- Gerar PDF da ficha de inscrição

#### Informações Exibidas por Inscrição

**Visão em Lista:**
- Número da inscrição
- Nome da equipe
- Categoria
- Número de participantes
- Nome do piloto
- Data da inscrição

**Detalhes Completos:**
- Todas as informações fornecidas no formulário de inscrição
- Dados do evento
- Dados da equipe
- Dados do veículo
- Dados completos do piloto
- Dados completos do navegador
- Dados dos auxiliares (se houver)
- Valor da inscrição

#### Ações do Administrador
- Visualizar lista de inscrições
- Filtrar inscrições
- Buscar inscrição específica
- Abrir detalhes de inscrição
- Gerar PDF da ficha
- Exportar dados (quando necessário)

#### Regras de Negócio
- Administrador pode apenas visualizar e consultar
- Não há funcionalidade de edição de inscrições
- Não há funcionalidade de exclusão de inscrições
- Sistema mantém registro permanente de todas as inscrições

---

## 6. FLUXOS IMPORTANTES DO SISTEMA

### 6.1 Fluxo de Inscrição em Evento

1. Usuário acessa página de inscrições
2. Usuário visualiza eventos disponíveis
3. Usuário pode filtrar eventos por mês
4. Usuário seleciona evento desejado
5. Sistema exibe formulário de inscrição
6. Usuário preenche dados da equipe e veículo (Etapa 1)
7. Usuário aceita termos de responsabilidade
8. Usuário avança para Etapa 2
9. Usuário preenche dados do piloto
10. Usuário avança para Etapa 3
11. Usuário preenche dados do navegador
12. Se houver auxiliares, usuário avança e preenche dados (Etapas 4 e 5)
13. Usuário revisa todos os dados
14. Usuário visualiza valores e dados de pagamento
15. Usuário pode gerar PDF para visualização prévia
16. Usuário confirma inscrição
17. Sistema gera número de inscrição único
18. Sistema salva dados
19. Sistema gera PDF da ficha oficial
20. Sistema envia email com dados da inscrição
21. Sistema exibe confirmação ao usuário
22. Usuário pode baixar PDF da ficha

### 6.2 Fluxo de Login Administrativo

1. Administrador acessa página de login
2. Administrador digita usuário e senha
3. Administrador submete formulário
4. Sistema valida credenciais
5. Se credenciais inválidas, sistema exibe erro e retorna ao passo 2
6. Se credenciais válidas, sistema gera token de autenticação
7. Sistema armazena token em cookie
8. Sistema redireciona para painel administrativo
9. Administrador visualiza opções de gerenciamento

### 6.3 Fluxo de Publicação de Notícia

1. Administrador acessa área de gerenciar notícias
2. Administrador inicia criação de nova notícia
3. Administrador preenche campos obrigatórios
4. Administrador verifica se imagem carrega corretamente
5. Administrador define se é notícia interna ou externa
6. Se interna, administrador preenche conteúdo completo
7. Se externa, administrador fornece link
8. Administrador pode pré-visualizar notícia
9. Administrador ajusta se necessário
10. Administrador salva notícia
11. Sistema confirma salvamento
12. Notícia fica imediatamente disponível no portal
13. Visitantes podem visualizar nova notícia

### 6.4 Fluxo de Upload de Arquivo

1. Administrador acessa área de gerenciar arquivos
2. Administrador clica em selecionar arquivos
3. Administrador escolhe um ou múltiplos arquivos
4. Sistema lista arquivos selecionados
5. Administrador pode remover arquivos da lista
6. Administrador confirma envio
7. Sistema faz upload dos arquivos
8. Sistema confirma sucesso
9. Arquivos ficam disponíveis na área de downloads
10. Visitantes podem baixar arquivos

### 6.5 Fluxo de Visualização de Fotos

1. Usuário acessa galeria de fotos
2. Sistema exibe anos disponíveis
3. Usuário seleciona ano desejado
4. Sistema busca fotos do ano selecionado na plataforma externa
5. Sistema exibe fotos em grade
6. Usuário pode clicar em foto para ampliar
7. Usuário visualiza foto em tamanho maior
8. Usuário pode navegar entre fotos ampliadas
9. Usuário pode fechar visualização ampliada
10. Usuário pode acessar álbum completo na plataforma externa

---

## 7. INTEGRAÇÕES EXTERNAS

### 7.1 Integração com Flickr (Galeria de Fotos)

**Objetivo:**
Obter fotos dos eventos para exibição na galeria

**Funcionamento:**
- Sistema consulta álbuns de fotos armazenados na plataforma Flickr
- Fotos são organizadas por ano
- Sistema diferencia álbuns por período (antes e após 2016)
- Usuário visualiza fotos diretamente no site
- Usuário pode acessar álbum completo no Flickr

**Dados Obtidos:**
- Lista de álbuns por ano
- Fotos de cada álbum
- Metadados das fotos

### 7.2 Integração com Youtube (Vídeos)

**Objetivo:**
Exibir vídeos recentes do canal do clube

**Funcionamento:**
- Sistema consulta playlist de uploads do canal
- Obtém os vídeos mais recentes
- Verifica se vídeos estão processados e disponíveis
- Exibe até 10 vídeos mais recentes

**Dados Obtidos:**
- Informações do vídeo (título, miniatura, ID)
- Data de publicação
- Status de processamento

### 7.3 Envio de Emails (Confirmação de Inscrição)

**Objetivo:**
Notificar organizadores sobre novas inscrições

**Funcionamento:**
- Ao confirmar inscrição, sistema envia email
- Email contém todos os dados da inscrição formatados
- Destinatário configurado recebe notificação

**Informações Enviadas:**
- Nome do evento
- Dados completos da equipe
- Dados de todos os participantes
- Dados do veículo

### 7.4 Geração de PDF (Ficha de Inscrição)

**Objetivo:**
Gerar documento oficial da inscrição

**Funcionamento:**
- Sistema usa template pré-definido
- Preenche template com dados da inscrição
- Gera PDF formatado
- Disponibiliza para download

**Conteúdo do PDF:**
- Cabeçalho com logotipos
- Número de inscrição
- Dados completos da inscrição
- Informações de pagamento
- Termos aceitos

---

## 8. REGRAS DE NEGÓCIO GERAIS

### 8.1 Numeração de Inscrições

- Cada categoria tem sua própria sequência numérica
- Números são gerados automaticamente em ordem crescente
- Primeira inscrição de cada categoria recebe número 1
- Números nunca são reutilizados
- Sequência continua mesmo após conclusão do evento

### 8.2 Categorias de Competição

**Categorias Disponíveis:**
- GRADUADO - para competidores experientes
- TURISMO - categoria intermediária
- NOVATOS 4x4 - iniciantes com veículos 4x4
- NOVATOS 4x2 - iniciantes com veículos 4x2

**Regras:**
- Cada equipe compete em apenas uma categoria
- Categoria é definida no momento da inscrição
- Categoria não pode ser alterada após confirmação

### 8.3 Composição de Equipes

**Formatos Permitidos:**
- 2 participantes: Piloto + Navegador
- 3 participantes: Piloto + Navegador + 1 Auxiliar
- 4 participantes: Piloto + Navegador + 2 Auxiliares

**Regras:**
- Piloto e Navegador são obrigatórios
- Auxiliares são opcionais
- Todos os participantes devem aceitar termo de responsabilidade

### 8.4 Valores e Pagamento

**Estrutura de Valores:**
- Piloto: R$ 250,00
- Navegador: R$ 250,00
- Cada Auxiliar: R$ 180,00

**Formas de Pagamento:**
- PIX via email
- PIX via CNPJ
- Pagamento deve incluir descrição com nome da equipe

### 8.5 Autenticação e Segurança

**Sessões Administrativas:**
- Token de autenticação válido por 24 horas
- Após expiração, usuário deve fazer login novamente
- Cada acesso a área administrativa verifica token
- Token inválido redireciona para página de login

**Proteção de Rotas:**
- Todas as rotas administrativas requerem autenticação
- Tentativa de acesso sem autenticação é bloqueada
- Cookies são utilizados para manter sessão

### 8.6 Publicação de Conteúdo

**Notícias:**
- Notícias publicadas ficam imediatamente visíveis
- Não há sistema de rascunhos ou agendamento
- Administrador pode editar ou excluir a qualquer momento
- Exclusão é permanente

**Arquivos:**
- Arquivos enviados ficam imediatamente disponíveis para download
- Não há limitação de quantidade
- Arquivos permanecem disponíveis indefinidamente

### 8.7 Visualização de Dados

**Cache:**
- Algumas áreas utilizam cache para melhor performance
- Cache é atualizado periodicamente
- Administrador pode forçar limpeza de cache quando necessário

**Histórico:**
- Sistema mantém histórico de inscrições
- Inscrições de eventos passados permanecem registradas
- Calendário mantém eventos passados para referência

---

## 9. VALIDAÇÕES E RESTRIÇÕES

### 9.1 Validações de Formulário de Inscrição

**Campos Obrigatórios:**
- Todos os campos marcados como obrigatórios devem ser preenchidos
- Sistema não permite avanço sem preencher campos obrigatórios de cada etapa

**Formato de Dados:**
- CPF: deve ter 14 caracteres (formato XXX.XXX.XXX-XX)
- Email: deve ter formato válido (contendo @ e domínio)
- Data: deve estar em formato válido
- Telefone: deve conter apenas números
- CEP: formato numérico

**Validações Específicas:**
- Data de nascimento deve ser anterior à data atual
- Email deve ser único para cada participante
- CPF deve ser único para cada participante
- Número de aceites de termo deve corresponder ao número de participantes

### 9.2 Validações Administrativas

**Gestão de Notícias:**
- Imagem obrigatória (URL válida)
- Título não pode estar vazio
- Data deve ser válida
- Link obrigatório para notícias externas
- Conteúdo obrigatório para notícias internas

**Upload de Arquivos:**
- Pelo menos um arquivo deve ser selecionado
- Arquivos devem ter nome válido

### 9.3 Restrições de Acesso

**Área Pública:**
- Sem restrições
- Acessível a qualquer visitante
- Não requer cadastro ou login

**Área Administrativa:**
- Acesso restrito a usuários autenticados
- Requer credenciais válidas
- Token de autenticação necessário

---

## 10. MENSAGENS DO SISTEMA

### 10.1 Mensagens de Sucesso

**Inscrição:**
- "Dados enviados com sucesso!"
- "Inscrição confirmada"
- "PDF gerado com sucesso"

**Administração:**
- "Notícia enviada ao Banco de dados"
- "Notícia alterada com sucesso!"
- "Notícia excluída com sucesso!"
- "Arquivos enviados com sucesso!"
- "Usuário logado com sucesso!"

### 10.2 Mensagens de Erro

**Autenticação:**
- "Usuário ou senha incorreto!"
- "Esse usuário não existe ou não foi encontrado!"
- "Usuário não autorizado!"

**Inscrição:**
- "Houve uma falha na inscrição!"
- "Erro ao gerar PDF"

**Administração:**
- "Erro ao enviar notícia ao Banco de Dados"
- "Erro ao alterar dados do Banco de Dados!"
- "Erro ao excluir notícia!"
- "Falha ao enviar os arquivos!"

### 10.3 Mensagens Informativas

**Navegação:**
- "Lembre-se de conferir como ficará a notícia na pré-visualização"
- "A inscrição só é possível com a aceitação do termo de responsabilidade"
- Avisos sobre manutenções programadas

---

## 11. INFORMAÇÕES DE CONTATO E REDES SOCIAIS

### 11.1 Dados de Contato

**Informações Exibidas:**
- Telefone: (62) 9 9133-6479
- Email: jubaofe@gmail.com
- Instagram: @rallydojubao

### 11.2 Links de Redes Sociais

**Plataformas:**
- Instagram: Link direto para perfil
- Youtube: Link direto para canal
- Email: Link para envio de email

**Localização:**
- Menu de navegação
- Rodapé de todas as páginas

---

## 12. CONSIDERAÇÕES FINAIS

### 12.1 Acessibilidade

O sistema é projetado para funcionar em:
- Computadores desktop
- Tablets
- Smartphones

Layout responsivo adapta-se ao tamanho da tela.

### 12.2 Navegação

**Menu Principal (Desktop):**
- Inscrições
- Notícias
- Galeria de Fotos
- Calendário
- Quem Somos
- Downloads

**Menu Mobile:**
- Hambúrguer expansível com as mesmas opções

**Rodapé:**
- Informações de contato
- Links para Termos de Uso e Política de Privacidade
- Link para Administração (Login)
- Links rápidos para principais seções

### 12.3 Identidade Visual

**Logotipos Exibidos:**
- JubãoFe Autoclube (logo principal)
- FAUGO (Federação de Automobilismo de Goiás)
- CBA (Confederação Brasileira de Automobilismo)

**Cores Predominantes:**
- Laranja (#f25c05) - destaque
- Preto - texto principal
- Branco - fundo e contraste

### 12.4 Conteúdo Dinâmico vs Estático

**Conteúdo Dinâmico (gerenciado pelo sistema):**
- Notícias
- Inscrições
- Arquivos para download
- Vídeos do Youtube
- Fotos do Flickr

**Conteúdo Estático (fixo nas páginas):**
- Informações sobre o clube (Quem Somos)
- Termos de Uso
- Política de Privacidade
- Estrutura de menu e navegação

---

**FIM DA DOCUMENTAÇÃO FUNCIONAL**

---

**Observações Importantes:**

Esta documentação descreve exclusivamente o comportamento funcional do sistema, omitindo detalhes de implementação técnica. O objetivo é fornecer uma visão completa de:
- O que o sistema faz
- Quem pode fazer o quê
- Quais informações são exibidas e coletadas
- Quais ações os usuários podem executar
- Quais regras de negócio são aplicadas

Esta documentação pode ser utilizada como base para:
- Treinamento de novos usuários
- Especificação de melhorias
- Desenvolvimento de sistema similar
- Auditoria de funcionalidades
- Documentação de requisitos
