# Boxio

> Sistema desktop de gestão e controle de estoque com foco em confiabilidade do saldo, rastreabilidade das movimentações e prevenção de falta inesperada de materiais.

![Python](https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/UI-PySide6-41CD52?logo=qt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Neon](https://img.shields.io/badge/Cloud%20Database-Neon-00E599)
![Cloudflare](https://img.shields.io/badge/Cloud-Cloudflare-F38020?logo=cloudflare&logoColor=white)
![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?logo=windows&logoColor=white)

## Sobre o projeto

O **Boxio** é um projeto autoral de software desktop desenvolvido para tornar o controle de estoque mais confiável e próximo da realidade operacional.

A proposta surgiu de um problema recorrente em operações que dependem de materiais físicos: o saldo registrado nem sempre representa com precisão o que realmente está disponível. Quando essa divergência só é percebida no momento em que um material é necessário, o impacto pode ser retrabalho, interrupções e falta inesperada de itens.

O Boxio centraliza cadastros, movimentações, lotes, validade, compras, histórico, filtros e indicadores em uma única aplicação, buscando aumentar a rastreabilidade das operações e reduzir surpresas no uso diário do estoque.

> **Nota sobre o código-fonte:** este repositório apresenta a documentação técnica, arquitetura e demonstração visual do projeto. O código-fonte completo é mantido em repositório privado por se tratar de um software autoral com utilização comercial.

---

## Problema que o Boxio busca resolver

Controles de estoque baseados em planilhas, registros descentralizados ou processos manuais podem gerar situações como:

- divergência entre o saldo registrado e a quantidade realmente disponível;
- falta inesperada de materiais;
- dificuldade para rastrear entradas, saídas e ajustes;
- pouca visibilidade sobre lotes e validade;
- retrabalho durante conferências;
- dificuldade para operar o mesmo sistema em múltiplos computadores;
- risco de mistura de dados quando o software atende organizações diferentes.

O objetivo do Boxio é melhorar a confiabilidade do estoque registrado por meio de regras de negócio, validações, rastreabilidade e consistência transacional.

---

## Principais funcionalidades

### Estoque e materiais

- Cadastro e manutenção de produtos e materiais.
- Controle de quantidade, unidade, categoria, fornecedor e validade.
- SKU gerado e padronizado automaticamente.
- Regras específicas para unidades inteiras e fracionáveis.
- Alertas e acompanhamento de disponibilidade.
- Filtros e pesquisa de informações.

### Movimentações

- Entradas, saídas e ajustes de estoque.
- Histórico detalhado de movimentações.
- Rastreabilidade por lote.
- Movimentações multilote dentro de uma mesma operação.
- Fila de movimentações pendentes antes da confirmação.
- Revisão consolidada antes da execução definitiva.
- Revalidação de disponibilidade no momento da confirmação.

### Lotes e validade

- Controle de lotes por produto.
- Quantidade disponível por lote.
- Datas de validade.
- Seleção do lote durante a movimentação.
- Controle de disponibilidade considerando movimentações pendentes.
- Ordenação cronológica correta de datas e horários.

### Compras e reposição

- Solicitações de compra.
- Acompanhamento de pendências.
- Recebimento e finalização de solicitações.
- Registro no histórico após a conclusão.
- Atividades recentes relacionadas ao fluxo de compras.

### Clientes e informações consolidadas

- Cadastro e pesquisa de clientes.
- Busca insensível a acentos e sinais diacríticos.
- Painel de análise do cliente.
- Indicadores e histórico consolidados.
- Classificações e situações especiais para apoio à análise.

### Produtividade e interface

- Filtros avançados.
- Exportação de dados para Excel.
- Tabelas com ordenação tipada, inclusive para datas e horários.
- Tooltips para textos longos.
- Interface desktop responsiva dentro da área útil do Windows.
- Cache local para melhorar a experiência de uso.
- Componentes visuais padronizados e reutilizados entre telas.

### Multiempresa e segurança

- Arquitetura multiempresa com bancos PostgreSQL/Neon separados por organização.
- Identificação e validação de tenant na inicialização.
- Credenciais de banco distintas para cada empresa.
- Uso de `boxio_app_user` com privilégios limitados no lugar da credencial owner/admin no computador cliente.
- Licenciamento comercial por computador.
- Prevenção de consumo duplicado de licenças pelo mesmo dispositivo.

---

## Demonstração do projeto

O projeto é apresentado publicamente por meio de screenshots com dados fictícios ou anonimizados. Nenhum dado real de cliente, credencial, token, identificador de tenant ou conexão de banco deve ser exposto nas imagens.

### Dashboard

![Dashboard do Boxio](docs/screenshots/01-dashboard.png)

**Demonstra:** visão geral do estoque, indicadores, alertas e atividades recentes.

### Inventário

![Inventário do Boxio](docs/screenshots/02-inventario.png)

**Demonstra:** gestão centralizada de produtos, quantidades, unidades, status e filtros.

### Lotes e validade

![Lotes e validade](docs/screenshots/03-lotes-validade.png)

**Demonstra:** rastreabilidade por lote, quantidade disponível e validade.

### Movimentação multilote

![Movimentação multilote](docs/screenshots/04-movimentacao-multilote.png)

**Demonstra:** distribuição da saída de um mesmo produto entre diferentes lotes dentro de uma única operação.

### Revisão da movimentação

![Revisão de movimentação](docs/screenshots/05-confirmacao-movimentacao.png)

**Demonstra:** conferência consolidada antes da execução definitiva.

### Histórico de movimentações

![Histórico de movimentações](docs/screenshots/06-historico.png)

**Demonstra:** rastreabilidade das entradas, saídas e ajustes realizados.

### Compras

![Compras](docs/screenshots/07-compras.png)

**Demonstra:** fluxo de solicitações, pendências e recebimentos.

### Análise de cliente

![Análise de cliente](docs/screenshots/08-analise-cliente.png)

**Demonstra:** consolidação de informações e indicadores relacionados ao cliente.

---

## Destaque técnico: movimentações multilote com consistência transacional

Um mesmo produto pode ter sua quantidade distribuída entre lotes diferentes antes da confirmação final.

Exemplo:

```text
Produto: Item A

Lote 1 -> Saída -> 2 unidades
Lote 2 -> Saída -> 3 unidades

Total da operação -> 5 unidades
```

As ações permanecem pendentes até a confirmação do usuário. Antes de gravar, o sistema revalida os lotes e executa as movimentações dentro de uma única transação.

```text
Revisar movimentações
        |
        v
Revalidar saldo dos lotes
        |
        v
BEGIN
  |- Lote 1: -2
  |- Lote 2: -3
COMMIT
```

Se alguma etapa falhar, a transação é revertida para evitar que o estoque fique parcialmente atualizado.

```text
Falha em uma das movimentações
        |
        v
ROLLBACK
        |
        v
Nenhuma linha é gravada parcialmente
```

Essa funcionalidade combina regra de negócio, experiência de uso e integridade de dados.

---

## Arquitetura multiempresa

O Boxio utiliza a mesma base de aplicação para diferentes organizações, mantendo os dados operacionais fisicamente separados em bancos distintos.

```mermaid
flowchart TD
    A[Boxio Desktop] --> B{Tenant configurado}
    B --> C[Empresa A]
    B --> D[Empresa B]
    C --> E[(Neon PostgreSQL A)]
    D --> F[(Neon PostgreSQL B)]
```

Cada instalação valida a correspondência entre a configuração local, o licenciamento e o banco associado à organização.

```text
Tenant configurado
        =
Customer ID da licença
        =
Tenant registrado no banco
```

Uma inconsistência bloqueia a inicialização antes da disponibilização dos dados.

A separação não depende apenas de filtros na interface: cada organização utiliza sua própria conexão e seu próprio banco operacional.

---

## Princípio do menor privilégio

O Boxio não precisa utilizar permanentemente a credencial administrativa do PostgreSQL no computador cliente.

```text
neondb_owner
   `-- administração, manutenção e migrations

boxio_app_user
   `-- operações normais da aplicação
```

A role de aplicação possui apenas os privilégios necessários para o funcionamento cotidiano do sistema, reduzindo o impacto potencial de erros ou exposição de credenciais.

---

## Licenciamento por computador

O licenciamento comercial é tratado separadamente dos dados operacionais por meio de Cloudflare Workers e D1.

O mecanismo foi evoluído para utilizar uma identidade mais estável do dispositivo e evitar que o mesmo computador consuma múltiplas ativações indevidamente.

```text
Mesmo computador
      |
      v
Identidade estável reconhecida
      |
      v
Reutiliza a ativação existente
```

Uma nova vaga é consumida somente quando um dispositivo ainda não autorizado precisa ser ativado.

---

## Tecnologias utilizadas

| Área | Tecnologia |
|---|---|
| Linguagem | Python |
| Interface desktop | PySide6 / Qt |
| Banco de dados | PostgreSQL |
| Banco gerenciado | Neon |
| Acesso ao banco | SQLAlchemy + Psycopg |
| Cache local | SQLite |
| Exportação de planilhas | OpenPyXL |
| Licenciamento | Cloudflare Workers + D1 |
| Empacotamento Windows | PyInstaller |
| Controle de versão | Git / GitHub |
| Plataforma principal | Windows |

---

## Arquitetura geral

```mermaid
flowchart LR
    UI[Interface PySide6] --> APP[Camada de aplicação]
    APP --> SERVICES[Serviços e regras de negócio]
    SERVICES --> ORM[SQLAlchemy / Psycopg]
    ORM --> NEON[(Neon PostgreSQL)]
    SERVICES --> CACHE[(Cache SQLite)]
    APP --> LICENSE[Licenciamento]
    LICENSE --> CF[Cloudflare Worker + D1]
```

### Visão simplificada das responsabilidades

```text
Interface
   |
   v
Regras de negócio / serviços
   |
   +--> PostgreSQL / Neon
   +--> Cache local
   +--> Exportação Excel
   `--> Licenciamento Cloudflare
```

Essa separação permite evoluir componentes sem concentrar todas as responsabilidades diretamente na interface gráfica.

---


### Ambiente de desenvolvimento

O projeto utiliza principalmente:

- Python 3.13+;
- PySide6;
- SQLAlchemy;
- Psycopg;
- OpenPyXL;
- PostgreSQL/Neon.

A distribuição Windows é gerada por meio do PyInstaller.

---

## Principais desafios de engenharia e soluções adotadas

### 1. Confiabilidade do saldo

**Desafio:** impedir que uma operação complexa deixe o estoque parcialmente atualizado.

**Solução:** validação de disponibilidade e movimentações multilote executadas dentro de uma transação atômica.

### 2. Ordenação cronológica de datas

**Desafio:** datas exibidas em formatos como `dd/MM/yyyy` não podem ser ordenadas alfabeticamente.

**Solução:** separação entre o texto exibido ao usuário e a chave temporal interna utilizada na ordenação.

### 3. Multiempresa

**Desafio:** impedir acesso cruzado entre organizações utilizando a mesma aplicação.

**Solução:** bancos separados, credenciais independentes e validação do tenant entre configuração, licença e banco.

### 4. Segurança das credenciais de banco

**Desafio:** evitar distribuir ao cliente a credencial owner/admin do PostgreSQL.

**Solução:** criação de uma role operacional com privilégios limitados para a aplicação.

### 5. Licenciamento por dispositivo

**Desafio:** impedir que o mesmo computador consuma mais de uma licença devido a variações na identificação da máquina.

**Solução:** identidade de dispositivo mais estável e reaproveitamento da ativação existente.

### 6. Distribuição para Windows

**Desafio:** executar a aplicação em computadores sem ambiente Python previamente configurado.

**Solução:** empacotamento comercial com PyInstaller e inclusão das dependências necessárias.

### 7. Interface em diferentes resoluções

**Desafio:** impedir que modais e botões fiquem escondidos atrás da barra de tarefas ou fora da área útil da tela.

**Solução:** dimensionamento baseado na área disponível do monitor e uso de rolagem interna quando necessário.

### 8. Evolução sem regressões

**Desafio:** adicionar funcionalidades mantendo as regras de negócio e componentes já validados.

**Solução:** evolução incremental, reutilização de componentes e testes específicos para funcionalidades críticas.

---

## Diferenciais técnicos do projeto

- O estoque é tratado com regras reais de lote, validade e disponibilidade, e não apenas como um número agregado.
- Movimentações envolvendo múltiplos lotes podem ser revisadas antes da execução.
- Operações multilote utilizam consistência transacional.
- O isolamento multiempresa é realizado também na infraestrutura de dados.
- Credenciais administrativas do banco são separadas das credenciais da aplicação.
- O licenciamento é tratado separadamente do banco operacional.
- O sistema foi preparado para uso em múltiplos computadores.
- Datas e horários possuem ordenação cronológica tipada.
- O projeto possui preocupação explícita com distribuição, operação, segurança e manutenção.

---

## Em evolução

O Boxio continua em desenvolvimento e possui frentes de evolução planejadas ou em fase de implementação, incluindo:

- distribuição centralizada de novas versões;
- atualização automática com verificação de integridade e estratégia de rollback;
- armazenamento externo e seguro dos históricos removidos do banco operacional;
- processo controlado de restauração de históricos;
- política formal de retenção de backups;
- expansão da arquitetura multiempresa para novas organizações;
- evolução contínua de indicadores, relatórios e automações operacionais.

> Itens ainda em implantação são apresentados como evolução do projeto e não como funcionalidades concluídas em produção.

---

## Competências demonstradas pelo projeto

### Desenvolvimento de software

- Python.
- PySide6 / Qt.
- PostgreSQL.
- SQLAlchemy e Psycopg.
- SQLite.
- OpenPyXL.
- Cloudflare Workers e D1.
- PyInstaller.

### Engenharia de software

- Modelagem e evolução de banco de dados.
- Regras de negócio e consistência transacional.
- Tratamento de concorrência.
- Arquitetura multiempresa.
- Controle de acesso e princípio do menor privilégio.
- Separação entre configuração e código.
- Tratamento de erros e validação de regressões.
- Evolução incremental de produto.
- Empacotamento e distribuição de aplicações Windows.

### Visão de produto

- Transformação de problemas operacionais em funcionalidades.
- Refinamento contínuo da experiência de uso.
- Priorização de confiabilidade e rastreabilidade.
- Evolução do sistema a partir de necessidades reais de operação.

---

## Status do projeto

**Projeto autoral em evolução contínua**, desenvolvido com foco em cenários reais de gestão e controle de estoque.

O Boxio é utilizado neste portfólio para demonstrar capacidade de analisar um problema, estruturar uma solução, tomar decisões arquiteturais e evoluir uma aplicação até um produto utilizável.

---

## Código-fonte e licença

O **Boxio** é um software autoral com utilização comercial.

Este repositório público contém apenas documentação, materiais de arquitetura e imagens de demonstração.

O código-fonte completo não é disponibilizado publicamente e não está autorizado para cópia, redistribuição ou reutilização sem permissão expressa do autor.

---

## Autor

Desenvolvido por **Sulivan Batista dos Santos**.

Projeto apresentado como parte do portfólio profissional nas áreas de desenvolvimento de software, aplicações desktop, banco de dados, integração cloud e automação de processos.

