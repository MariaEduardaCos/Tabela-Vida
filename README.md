# Tabela de Vida Ecológica e Análise de Fator-Chave

Aplicação web full-stack para organizar coletas de campo e analisar a mortalidade de pragas agrícolas ao longo dos estágios de desenvolvimento. O sistema transforma contagens por talhão e amostra em tabelas de vida, indicadores de mortalidade, correlações, regressões e rankings do estágio crítico, apoiando estudos de ecologia de populações e manejo integrado de pragas (MIP).

O projeto foi estruturado no contexto acadêmico da UniRV, com catálogos de culturas, pragas e áreas experimentais de Rio Verde (GO). Os dados iniciais incluídos no banco são dados de demonstração para executar e avaliar o fluxo completo; eles não devem ser apresentados como resultados científicos validados.

## O que o sistema faz

- **Seleção do contexto de estudo:** cultura agrícola, praga-alvo, área experimental, número de talhões e amostras por talhão.
- **Catálogo inicial:** 8 culturas, 30 registros de pragas associados às culturas e 4 áreas experimentais cadastradas no seed.
- **Coleta de dados:** edição das contagens por estágio de desenvolvimento, talhão e amostra, incluindo importação por colagem de células copiadas do Excel.
- **Georreferenciamento:** visualização dos pontos de coleta em mapa Leaflet, com camadas de ruas e imagem de satélite.
- **Tabela de vida por talhão:** cálculo de `lx`, `dx`, `100qx`, `100rx`, mortalidade marginal, `k` e `K total`.
- **Tabela média:** médias, desvio-padrão, erro-padrão, mortalidade indispensável e sobrevivência até a fase adulta.
- **Análise de fator-chave:** matriz de valores de `k`, correlação de Pearson, regressão linear com ANOVA, gráficos de dispersão e identificação do estágio crítico.
- **Ranking de criticidade:** ordenação dos estágios por critérios como mortalidade indispensável, `k` médio, `R²` e potencial de aumento populacional.
- **Persistência de cenários:** criação, edição, duplicação e exclusão de cenários analíticos, com sincronização das coletas no PostgreSQL.
- **Exportação visual:** download de gráficos em SVG.

As referências metodológicas citadas no código e no script do banco são Varley & Gradwell, Podoler & Rogers e Pereira et al. (2018).

## Arquitetura

```mermaid
flowchart LR
    U[Usuário] --> F[Angular 18<br/>componentes standalone e Signals]
    F -->|HTTP/JSON| B[NestJS 11<br/>controllers, services e repositories]
    B -->|SQL parametrizado e transações| P[(PostgreSQL)]
    F --> L[Leaflet<br/>OpenStreetMap e Esri World Imagery]
    B --> M[Motor matemático<br/>tabela de vida e estatística]
    F --> M2[Cálculos interativos<br/>no navegador]
```

### Frontend

- Angular 18 com componentes standalone, Signals e `FormsModule`.
- TypeScript em modo estrito.
- Leaflet para o mapa de coleta.
- Componentes separados para cenários, coleta, tabela de vida, tabela média, matriz de `k`, correlação/regressão, gráficos, ranking, mapa e importação.
- A URL da API está atualmente fixa em `http://localhost:3000/api` nos serviços Angular.

### Backend

- NestJS 11 sobre Express, organizado em módulos, controllers, services e repositories.
- PostgreSQL acessado com `pg`, consultas parametrizadas e transações nas operações compostas de cenários.
- Endpoint de análise matemática independente da persistência.
- Inicialização automática do banco e da carga inicial quando o esquema ainda não existe ou o catálogo está vazio.

### Banco de dados

O modelo relacional contém usuários, áreas experimentais, culturas, pragas, cenários analíticos, fases de desenvolvimento, talhões, amostras georreferenciadas e contagens por fase. O script principal fica em [`backend/database/script.sql`](backend/database/script.sql).

> **Atenção:** esse script é também um seed de restauração. Ele remove e recria as tabelas do sistema. Execute-o somente em um banco descartável de desenvolvimento ou demonstração, nunca sobre dados que precisem ser preservados.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Frontend | Angular 18, TypeScript, RxJS, Signals, SCSS, Leaflet |
| Backend | NestJS 11, Node.js, TypeScript, Express |
| Banco de dados | PostgreSQL 14+ |
| Qualidade | TypeScript strict, builds separados e GitHub Actions |
| Mapas | Leaflet, OpenStreetMap e Esri World Imagery |

## Como executar localmente

### Pré-requisitos

- Node.js 20.11+ ou 22 LTS;
- npm;
- PostgreSQL 14 ou superior em execução;
- um usuário PostgreSQL com permissão para criar o banco `tabela_de_vida`, ou um banco já criado com esse nome.

### 1. Configurar o backend

As variáveis reconhecidas pelo código estão em [`.env.example`](.env.example). O backend ainda não carrega esse arquivo automaticamente, portanto exporte as variáveis no terminal antes de iniciar:

```bash
export PORT=3000
export PGHOST=localhost
export PGPORT=5432
export PGUSER=postgres
export PGPASSWORD='sua-senha-local'
export PGDATABASE=tabela_de_vida
```

No PowerShell:

```powershell
$env:PORT = "3000"
$env:PGHOST = "localhost"
$env:PGPORT = "5432"
$env:PGUSER = "postgres"
$env:PGPASSWORD = "sua-senha-local"
$env:PGDATABASE = "tabela_de_vida"
```

Depois instale, compile e inicie a API:

```bash
cd backend
npm ci
npm run build
npm start
```

A API ficará em `http://localhost:3000/api`. Verificação rápida:

```bash
curl http://localhost:3000/api/health
```

Na primeira inicialização, o backend tenta criar o banco configurado e aplicar o esquema/seed se necessário. Use um banco descartável para essa demonstração.

### 2. Executar o frontend

Em outro terminal:

```bash
cd tabela-de-vida
npm ci
npm start
```

Abra `http://localhost:4200`.

Os scripts `start-backend.sh` e `start-frontend.sh` também existem na raiz, mas os comandos acima são o caminho mais previsível para avaliação. Em especial, o script do backend tenta encerrar processos/containers que ocupem a porta 3000.

## Principais endpoints

| Método | Rota | Finalidade |
| --- | --- | --- |
| `GET` | `/api/health` | Estado da API e conexão com o banco |
| `GET` | `/api/catalogo/culturas` | Culturas e pragas associadas |
| `GET` | `/api/catalogo/areas-unirv` | Áreas experimentais cadastradas |
| `GET` | `/api/cenarios` | Lista de cenários analíticos |
| `POST` | `/api/cenarios` | Criação de cenário |
| `PUT` | `/api/cenarios/:id/coleta` | Sincronização da coleta |
| `PATCH` | `/api/cenarios/:id/talhoes/:num/contagem` | Atualização de uma contagem |
| `POST` | `/api/cenarios/:id/duplicar` | Duplicação de cenário |
| `DELETE` | `/api/cenarios/:id` | Exclusão de cenário |
| `POST` | `/api/analise/calcular` | Cálculo completo a partir de talhões e fases |
| `POST` | `/api/database/seed` | Restauração destrutiva da carga inicial |

O endpoint de seed não possui autenticação no estado atual e não deve ser exposto publicamente sem proteção.

## Estrutura do repositório

```text
.
├── backend/
│   ├── database/script.sql       # esquema e carga inicial
│   └── src/
│       ├── controllers/          # rotas REST
│       ├── modules/              # módulos NestJS
│       ├── repositories/         # acesso ao PostgreSQL
│       └── services/             # regras e motor matemático
├── tabela-de-vida/
│   ├── public/assets/            # imagens usadas pela interface
│   └── src/app/
│       ├── components/           # telas e visualizações
│       ├── life-table.math.ts    # cálculos estatísticos
│       └── life-table.service.ts # estado e integração com a API
├── .env.example
└── .github/workflows/ci.yml
```

## Verificações automatizadas

O workflow de CI executa, em jobs separados:

```bash
# backend
cd backend
npm ci
npm run build

# frontend
cd tabela-de-vida
npm ci
npm run build
```

O job do backend também sobe um PostgreSQL descartável, inicia a API compilada e verifica `GET /api/health`, exercitando a criação do esquema e a carga inicial em ambiente isolado.

Ainda não há suíte de testes unitários ou E2E no repositório. Os próximos testes mais valiosos são os do motor matemático, usando a planilha de referência como caso de regressão, e testes de integração dos endpoints de cenários.

## Limitações e próximos passos

- Adicionar autenticação e autorização, especialmente para exclusão e restauração do banco.
- Mover a URL da API do frontend para configuração por ambiente.
- Remover credenciais padrão do código e falhar de forma explícita quando `PGPASSWORD` não estiver definida fora do desenvolvimento local.
- Criar testes unitários para os cálculos e testes de integração para a API.
- Publicar uma demonstração com banco descartável e capturas de tela no README.
- Documentar autoria, licença e procedência das imagens antes de reutilizá-las fora do contexto acadêmico.

## English summary

**Ecological Life Table & Key-Factor Analysis** is a full-stack Angular, NestJS, and PostgreSQL application for agricultural pest population studies. It manages field-collection scenarios by crop, pest, experimental area, plot, and sample; maps georeferenced collection points with Leaflet; and computes life-table indicators, indispensable mortality, Pearson correlations, linear-regression ANOVA, critical-stage charts, and stage-criticality rankings.
