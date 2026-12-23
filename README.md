<div align="center">

# FisioMove

**Exercícios de fisioterapia em casa, com a câmera do celular contando as repetições e o fisioterapeuta acompanhando cada sessão.**

React Native · TypeScript · FastAPI · PostgreSQL · YOLO26-Pose no aparelho

[Demonstração](#demonstração) · [Como funciona](#como-funciona) · [Guia do paciente](#guia-do-paciente) · [Guia do fisioterapeuta](#guia-do-fisioterapeuta) · [Como executar](#como-executar)

</div>

> [!IMPORTANT]
> O FisioMove é um projeto acadêmico (Projeto Final Integrador, PFI, da Universidade de Fortaleza, UNIFOR) e **ainda não está completo**. Ele apoia a rotina de exercícios, mas **não faz diagnóstico, não corrige o movimento e não substitui o fisioterapeuta**. A regra de contagem por câmera é uma demonstração técnica, sem validação clínica.

## Sumário

- [O que é](#o-que-é)
- [Demonstração](#demonstração)
- [Como funciona](#como-funciona)
- [Acesso ao aplicativo](#acesso-ao-aplicativo)
- [Guia do paciente](#guia-do-paciente)
- [Guia do fisioterapeuta](#guia-do-fisioterapeuta)
- [Como a câmera conta as repetições](#como-a-câmera-conta-as-repetições)
- [Pontuação e progresso](#pontuação-e-progresso)
- [Uso sem internet](#uso-sem-internet)
- [Privacidade e segurança](#privacidade-e-segurança)
- [Arquitetura](#arquitetura)
- [Como executar](#como-executar)
- [API](#api)
- [Testes e qualidade](#testes-e-qualidade)
- [Solução de problemas](#solução-de-problemas)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Documentação e contribuição](#documentação-e-contribuição)
- [Créditos e licenças](#créditos-e-licenças)

## O que é

Quem faz fisioterapia costuma receber exercícios para repetir em casa. Sem acompanhamento, é fácil perder a conta das repetições, esquecer como se faz o movimento ou desistir. O fisioterapeuta, por sua vez, só descobre o que aconteceu na consulta seguinte.

O FisioMove liga os dois lados no mesmo aplicativo:

| Paciente | Fisioterapeuta |
| --- | --- |
| Vê o treino prescrito, com imagens e instruções | Cadastra pacientes e libera o acesso deles |
| Faz o exercício com contagem pela câmera ou por toque | Monta treinos com séries, repetições, descanso e orientação |
| Acompanha histórico e progresso | Vê as sessões realizadas e o progresso semanal |
| Lê os recados do fisioterapeuta | Escreve recados para o paciente e notas privadas |

O perfil da conta, definido no servidor, decide qual das duas experiências é aberta depois do login.

## Demonstração

| Paciente | Fisioterapeuta |
| :---: | :---: |
| <a href="docs/media/demo-paciente.mp4"><img src="docs/media/demo-paciente.gif" width="260" alt="Gravação do paciente preparando o celular, fazendo o treino com a câmera contando as repetições e vendo o resumo"></a> | <a href="docs/media/demo-fisioterapeuta.mp4"><img src="docs/media/demo-fisioterapeuta.gif" width="260" alt="Gravação do fisioterapeuta vendo pacientes, treinos, progresso e observações"></a> |
| [Ver o vídeo completo](docs/media/demo-paciente.mp4) | [Ver o vídeo completo](docs/media/demo-fisioterapeuta.mp4) |

As prévias estão aceleradas; os vídeos estão na velocidade normal e sem som. O vídeo do paciente foi gravado em um iPhone: as linhas sobre o braço são os pontos que o app reconhece, e as repetições são contadas pela câmera. O rosto foi borrado por privacidade.

As telas estáticas deste guia usam pacientes fictícios e foram capturadas no simulador do iPhone, que não tem câmera. Por isso algumas mostram o aviso "Não encontramos a câmera".

## Como funciona

```mermaid
flowchart LR
    A[Fisioterapeuta<br>cadastra o paciente] --> B[Entrega a<br>senha provisória]
    B --> C[Paciente entra<br>e cria a própria senha]
    A --> D[Monta e publica<br>o treino]
    D --> E[Paciente faz<br>a sessão]
    C --> E
    E --> F[Resultado enviado<br>ao servidor]
    F --> G[Fisioterapeuta<br>acompanha]
    G -->|ajusta o treino<br>ou escreve um recado| D
```

1. O fisioterapeuta cadastra o paciente e gera uma senha provisória.
2. O paciente entra, troca a senha e encontra o treino publicado.
3. Antes de começar, o app ajuda a posicionar o celular e a conferir o enquadramento.
4. Durante o exercício, as repetições são contadas pela câmera ou por toque.
5. Ao terminar, só o **resultado** (séries, repetições, tempo e forma de contagem) vai para o servidor. As imagens nunca saem do celular.
6. O fisioterapeuta vê a sessão e ajusta o treino ou escreve um recado.

## Acesso ao aplicativo

<p>
  <img src="docs/media/boas-vindas.jpg" width="220" alt="Tela de boas-vindas com as opções Sou aluno e Sou professor">
  <img src="docs/media/login.jpg" width="220" alt="Primeiro passo do login, pedindo o e-mail">
</p>

- **Não há cadastro público.** O primeiro fisioterapeuta é criado por linha de comando, e cada paciente é cadastrado pelo próprio fisioterapeuta.
- **O login tem dois passos:** e-mail e depois senha.
- **A senha provisória precisa ser trocada** no primeiro acesso. Até lá, nenhuma outra tela é liberada.
- **Quem esquece a senha** pede uma nova provisória ao fisioterapeuta.
- **A sessão continua ativa** entre aberturas do app. Para sair, use **Configurações → Sair da conta**.

## Guia do paciente

O paciente tem três abas: **Início**, **Exercícios** e **Configurações**.

### Início e treino

<p>
  <img src="docs/media/paciente-inicio.jpg" width="220" alt="Início do paciente com o treino disponível">
</p>

O **Início** leva direto ao treino publicado. Em **Exercícios → Meu treino** aparecem os exercícios com lado do corpo, séries, repetições e a orientação do profissional.

### Preparar o celular

<p>
  <img src="docs/media/paciente-preparo.jpg" width="220" alt="Tela Prepare o celular com as orientações de posicionamento">
  <img src="docs/media/paciente-enquadramento.jpg" width="220" alt="Tela Confira o enquadramento">
</p>

1. Deixe o celular em pé, em um lugar firme, na altura do peito.
2. Afaste-se até o braço do exercício aparecer inteiro. Se o treino usa os dois lados, os dois braços precisam aparecer.
3. Prefira um lugar claro, com a luz à sua frente.
4. Autorize a câmera quando o celular pedir e confira o enquadramento.

O app usa a câmera frontal, a mesma do lado da tela.

### Fazer o exercício

<p>
  <img src="docs/media/paciente-execucao.jpg" width="220" alt="Execução do exercício com contador de repetições">
  <img src="docs/media/paciente-como-fazer.jpg" width="220" alt="Tela Como fazer, com imagem e instruções do movimento">
  <img src="docs/media/paciente-conclusao.jpg" width="220" alt="Tela Treino concluído com o resumo">
</p>

- **Contagem pela câmera:** disponível quando o fisioterapeuta a ativou naquele exercício. O app conta sozinho.
- **Contagem por toque:** toque ao terminar cada repetição. É o modo padrão dos outros exercícios.
- **Contar manualmente:** desliga a câmera como contadora naquele exercício. Só uma origem conta por vez, então nada é contado em dobro.
- **Como fazer:** pausa o treino e mostra imagens, instruções e a orientação do profissional.
- **Pausar:** congela a contagem e o tempo. O descanso entre séries começa e termina sozinho.
- **Avisos:** cada repetição contada gera uma vibração curta, e o leitor de tela anuncia repetições e séries.

Se o paciente encerrar **antes da primeira repetição**, a sessão é descartada. **Depois dela**, é enviada como interrompida, com as repetições já feitas.

### Histórico, progresso e recados

<p>
  <img src="docs/media/paciente-progresso.jpg" width="220" alt="Progresso semanal do paciente">
  <img src="docs/media/paciente-recados.jpg" width="220" alt="Recados do fisioterapeuta">
</p>

- **Histórico:** lista as sessões concluídas e interrompidas.
- **Progresso:** resume a semana em sessões e repetições.
- **Recados do fisioterapeuta:** mostra as mensagens que o profissional escolheu compartilhar.
- **Configurações:** reúne o perfil, o nome do fisioterapeuta, os recados e a saída da conta.

## Guia do fisioterapeuta

O fisioterapeuta também tem três abas: **Pacientes**, **Acompanhamento** e **Configurações**.

### Pacientes e acesso

<p>
  <img src="docs/media/fisio-pacientes.jpg" width="220" alt="Lista de pacientes com busca">
  <img src="docs/media/fisio-cadastro.jpg" width="220" alt="Formulário de cadastro de paciente">
  <img src="docs/media/fisio-ficha.jpg" width="220" alt="Ficha do paciente com contato e acesso ao aplicativo">
</p>

1. Toque em **Cadastrar paciente** e informe o nome. E-mail e telefone são opcionais no cadastro, mas o e-mail é usado para entrar no app.
2. Na ficha, toque em **Liberar acesso ao app**.
3. Entregue a senha provisória ao paciente. **Ela aparece uma única vez.**
4. Se ele esquecer a senha, use **Redefinir senha provisória**.

Um paciente só pode ser excluído enquanto não tem registros clínicos. Cada fisioterapeuta vê somente os pacientes vinculados a ele.

### Montar e publicar um treino

<p>
  <img src="docs/media/fisio-acompanhamento.jpg" width="220" alt="Acompanhamento do paciente com treinos e observações">
  <img src="docs/media/fisio-treino-editor.jpg" width="220" alt="Editor do treino com lado, séries, repetições e descanso">
  <img src="docs/media/fisio-revisar.jpg" width="220" alt="Tela Revisar treino">
</p>

Em **Acompanhamento**, abra o paciente e crie um treino:

1. **Adicione os exercícios** do catálogo ou da biblioteca de referência.
2. **Defina** lado, séries, repetições por série, descanso e, se quiser, uma orientação.
3. **Ative a contagem pela câmera**, se fizer sentido. Ela funciona com um lado só, direito ou esquerdo.
4. **Revise e publique.** O paciente só vê treinos publicados.

| Estado | O que significa |
| --- | --- |
| Rascunho | Em edição, invisível para o paciente |
| Publicado | Disponível para o paciente |
| Arquivado | Fora de uso. Desarquivar cria um novo rascunho |

Cada mudança publicada gera uma nova revisão. As sessões antigas continuam ligadas à versão que o paciente realmente fez.

### Biblioteca de exercícios

<p>
  <img src="docs/media/fisio-biblioteca.jpg" width="220" alt="Biblioteca de referência com busca">
  <img src="docs/media/fisio-biblioteca-detalhe.jpg" width="220" alt="Detalhe de um exercício da biblioteca">
</p>

A biblioteca consulta a [OpenExerciseBase](https://github.com/OpenExerciseBase/OpenExerciseBase-Database), com busca em português e inglês e filtro por parte do corpo. Ao adicionar um exercício ao catálogo, o fisioterapeuta escolhe os lados permitidos, e o app guarda a origem, a licença e até seis imagens. A tradução pode ser ajustada depois.

> [!NOTE]
> Adicionar ao catálogo registra a **escolha do fisioterapeuta para uso acadêmico**. Não é uma validação clínica. As traduções incluídas no projeto não foram revisadas por um fisioterapeuta.

### Sessões, progresso e observações

<p>
  <img src="docs/media/fisio-progresso.jpg" width="220" alt="Sessões e progresso do paciente visto pelo fisioterapeuta">
</p>

- **Sessões e progresso:** mostra o resumo da semana e cada sessão realizada.
- **Observações:** ao escrever, o fisioterapeuta escolhe quem pode ver. A nota pode ser um recado para o paciente ou ficar restrita ao profissional.

## Como a câmera conta as repetições

Todo o processamento acontece no celular:

```mermaid
flowchart LR
    A[Câmera frontal<br>640 × 480] --> B[Redução para<br>384 × 384]
    B --> C[YOLO26-Pose<br>via ExecuTorch]
    C --> D[Ombro, cotovelo<br>e punho]
    D --> E[Ângulo<br>do cotovelo]
    E --> F[Máquina de<br>estados]
    F --> G[+1 repetição]
```

1. A câmera entrega os quadros. Se o modelo ainda está ocupado, o quadro é descartado para não acumular atraso.
2. O modelo encontra os pontos do corpo, e o app usa ombro, cotovelo e punho do lado prescrito.
3. O ângulo do cotovelo é calculado e suavizado com as leituras recentes.
4. Uma repetição só conta quando o braço faz o ciclo completo: **estendido → flexionado → estendido**.

A regra incluída se chama `demo-elbow-flexion:v1`:

| Parâmetro | Valor |
| --- | --- |
| Braço estendido | 145° a 180° |
| Braço flexionado | 40° a 100° |
| Confiança mínima dos pontos | 0,5 |
| Duração mínima de um ciclo | 900 ms |
| Intervalo máximo entre leituras | 700 ms |
| Validação clínica | **Não** |

Esses valores servem para demonstrar a técnica. O app conta ciclos e **não avalia se o movimento foi bem executado**.

O resultado informa como cada exercício foi contado: `automatic` (câmera), `manual` (toque) ou `mixed` (começou na câmera e terminou no toque).

## Pontuação e progresso

- Cada repetição registrada vale **1 ponto**.
- O máximo é o que foi prescrito (séries × repetições). **Fazer além do prescrito não rende pontos**, para não estimular excesso.
- Os pontos são calculados no servidor. O app não envia pontuação.
- A pontuação não é uma avaliação clínica.
- Hoje ela existe **somente na API**: as telas mostram sessões e repetições, não pontos.

## Uso sem internet

Depois que o treino foi carregado, uma queda de conexão não apaga a sessão em andamento. O resultado entra em uma fila criptografada no aparelho e é enviado quando a rede volta.

- O app tenta novamente sozinho, com intervalos crescentes, até **8 vezes**. Também existe o botão **Tentar enviar agora**.
- Cada sessão tem um identificador próprio. Se o mesmo envio chegar duas vezes, o servidor devolve a sessão já registrada, sem duplicar.

## Privacidade e segurança

| Tema | Como é tratado |
| --- | --- |
| Imagens da câmera | Processadas no celular, nunca gravadas nem enviadas. A API não tem rota para isso |
| Pontos do corpo | Também ficam no celular. Só o resultado da sessão é enviado |
| Senhas | Guardadas com hash Argon2 no servidor e nunca salvas no celular |
| Sessão de login | Token de acesso curto e token de renovação rotativo, guardados no Keychain (iOS) ou Keystore (Android) |
| Acesso aos dados | Exige vínculo ativo entre fisioterapeuta e paciente. Sem vínculo, a resposta é 404 |
| Notas privadas | Filtradas no servidor antes da paginação, sem revelar ao paciente que existem |

## Arquitetura

```mermaid
flowchart TB
    subgraph Celular
        UI[Telas React Native]
        V[Visão computacional]
        E[Motor de repetições]
        Q[Fila criptografada]
        V --> E --> UI --> Q
    end
    subgraph Servidor
        API[FastAPI] --> DB[(PostgreSQL)]
    end
    Q -->|HTTPS: somente resultados| API
    API -->|consulta de exercícios| O[OpenExerciseBase]
```

| Camada | Tecnologias |
| --- | --- |
| Aplicativo | React Native 0.87, React 19, TypeScript estrito, React Navigation 7 |
| Visão computacional | VisionCamera 5, React Native ExecuTorch 0.11, YOLO26-Pose |
| API | Python 3.12+, FastAPI, SQLAlchemy 2, Pydantic, Alembic |
| Banco de dados | PostgreSQL 15 |
| Qualidade | Jest, ESLint, Prettier, pytest, Ruff, GitHub Actions |

```text
fisiomove/
├── mobile/                  # aplicativo
│   ├── src/
│   │   ├── screens/         # telas de acesso, paciente e fisioterapeuta
│   │   ├── features/
│   │   │   ├── vision/          # câmera e estimativa de pose
│   │   │   ├── exercise-engine/ # ângulos e contagem de repetições
│   │   │   └── session/         # execução do treino
│   │   ├── sync/            # fila e reenvio de sessões
│   │   └── services/        # chamadas à API
│   └── __tests__/
├── backend/
│   ├── app/modules/         # um módulo por domínio
│   ├── migrations/          # versões do banco (Alembic)
│   ├── scripts/             # dados fictícios e migração
│   └── tests/
└── docs/                    # contratos, módulos, validação e mídia
```

No backend, cada domínio segue o mesmo caminho: `router.py` recebe a requisição, `services.py` aplica as regras e `models.py` descreve as tabelas.

<details>
<summary><b>Modelo de dados</b></summary>

```mermaid
erDiagram
    users ||--o{ refresh_tokens : possui
    users ||--o| physiotherapist_profiles : tem
    users |o--o| patients : acessa
    users ||--o{ professional_patient_links : atende
    patients ||--o{ professional_patient_links : vinculado
    patients ||--o{ workouts : recebe
    workouts ||--o{ workout_revisions : versiona
    workout_revisions ||--o{ workout_items : contem
    exercises ||--o{ workout_items : prescrito
    exercises ||--o{ exercise_images : ilustrado
    exercises ||--o{ exercise_approval_events : registra
    patients ||--o{ session_results : realiza
    workout_revisions ||--o{ session_results : origina
    patients ||--o{ notes : sobre
```

</details>

## Como executar

### Requisitos

- Git, Python 3.12+ e PostgreSQL (ou Docker)
- Node.js 22.13+
- **iPhone:** macOS, Xcode, Ruby com Bundler e iOS 17+
- **Android:** Android Studio, SDK configurado e Android 8.0+ (API 26)

```bash
git clone https://github.com/lumab23/fisiomove.git
cd fisiomove
```

### 1. Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
cp .env.example .env
```

Gere uma chave e coloque-a em `AUTH_SECRET_KEY`, no arquivo `.env`:

```bash
python -c 'import secrets; print(secrets.token_urlsafe(48))'
```

Ajuste também `DATABASE_URL` para um banco PostgreSQL **já criado**. Depois, crie as tabelas e o primeiro fisioterapeuta:

```bash
alembic upgrade head
python -m app.modules.auth.cli create-physiotherapist --email profissional@example.com
```

A senha é pedida no terminal e trocada no primeiro login. Para iniciar a API:

```bash
uvicorn app.main:app --reload
```

Confira em <http://127.0.0.1:8000/health>. Todas as variáveis estão explicadas em [`backend/README.md`](backend/README.md).

<details>
<summary><b>Alternativa com Docker</b></summary>

Defina `POSTGRES_PASSWORD`, `DOCKER_DATABASE_URL` e `AUTH_SECRET_KEY` no `.env`. A senha precisa ser a mesma nas duas primeiras. Depois:

```bash
docker compose up --build
```

O Compose sobe o banco, aplica as migrações e inicia a API em `127.0.0.1:8000`.

</details>

<details>
<summary><b>Dados fictícios para demonstração</b></summary>

Preencha as variáveis `DEMO_*` descritas em `.env.example` no arquivo ignorado `backend/.env.demo`, com senhas de 12 a 128 caracteres, e carregue-as antes de executar:

```bash
set -a; source .env.demo; set +a
python -m scripts.seed_demo
```

O script pode ser repetido e se recusa a rodar em produção.

</details>

### 2. Aplicativo

```bash
cd mobile
npm ci
npm start
```

Em outro terminal, também em `mobile/`:

**Android**

```bash
npm run android
```

**iPhone (simulador)**

```bash
cd ios
bundle install
bundle exec pod install
cd ..
npm run ios
```

### 3. Celular físico

A câmera só funciona de verdade em um aparelho. O celular precisa alcançar o computador pela rede:

1. Inicie a API aceitando conexões da rede local:

   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0
   ```

2. Crie `mobile/.env` com o IP do computador, sem `/api/v1`:

   ```dotenv
   FISIOMOVE_DEV_API_ORIGIN=http://192.168.1.20:8000
   ```

3. Reinicie o Metro com `npm start -- --reset-cache` e instale o app. No iPhone, escolha seu time de assinatura no Xcode.

| Onde o app roda | Endereço padrão da API |
| --- | --- |
| Simulador do iPhone | `http://127.0.0.1:8000` |
| Emulador Android | `http://10.0.2.2:8000` |
| Celular físico | `FISIOMOVE_DEV_API_ORIGIN` |
| Versão de produção | `FISIOMOVE_API_ORIGIN`, obrigatoriamente HTTPS |

## API

As rotas ficam em `/api/v1`. Com a API em execução, a documentação interativa fica em <http://127.0.0.1:8000/docs>.

<details>
<summary><b>Ver rotas</b></summary>

| Área | Rotas |
| --- | --- |
| Autenticação | `POST /auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/change-password` · `GET /auth/me` |
| Pacientes | `GET, POST /patients` · `GET, PATCH, DELETE /patients/{id}` · `POST /patients/{id}/access` · `GET /me/profile` |
| Treinos | `GET, POST /patients/{id}/workouts` · `GET /me/workouts` · `GET, PATCH, DELETE /workouts/{id}` · `POST /workouts/{id}/publish`, `/archive`, `/unarchive` |
| Observações | `GET, POST /patients/{id}/notes` · `GET /me/notes` · `PATCH, DELETE /notes/{id}` |
| Sessões | `GET, POST /me/sessions` · `GET /me/sessions/{id}` · `GET /patients/{id}/sessions` · `GET /patients/{id}/sessions/{session_id}` |
| Progresso | `GET /me/progress` · `GET /patients/{id}/progress` (exigem `period_start` e `period_end`) |
| Exercícios | `GET /exercises` · `GET /exercises/{id}` · `GET /exercises/{id}/images/{position}` · `PUT /exercises/{id}/localization` |
| Biblioteca | `GET /exercise-library` · `GET /exercise-library/{external_id}` · `POST /exercise-library/{external_id}/catalog` |
| Fisioterapeuta | `GET, PUT /me/physiotherapist-profile` · `GET /me/physiotherapist` |
| Situação da API (sem prefixo) | `GET /health` · `GET /ready` (banco e migrações) |

</details>

Os contratos completos estão em [`docs/contracts`](docs/contracts/README.md).

## Testes e qualidade

**Backend**, em `backend/`:

```bash
ruff check . && ruff format --check . && pytest
```

**Aplicativo**, em `mobile/`:

```bash
npm run lint && npm run type-check && npm test && npm run format:check
```

Os testes do backend usam um SQLite temporário. Os que dependem de PostgreSQL só rodam com `FISIOMOVE_TEST_POSTGRES_URL` apontando para um servidor de teste. O GitHub Actions executa as verificações do backend com PostgreSQL.

## Solução de problemas

| Problema | O que fazer |
| --- | --- |
| O app abre no celular, mas não carrega dados | Confira se celular e computador estão na mesma rede e se o IP em `FISIOMOVE_DEV_API_ORIGIN` é o atual. Redes de universidades e alguns roteadores de celular isolam os aparelhos |
| O IP mudou | Atualize `mobile/.env` e reinicie o Metro com `--reset-cache` |
| "Não encontramos a câmera" | É esperado no simulador. Use um celular físico |
| `Encoding::CompatibilityError` no `pod install` | Execute `export LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8` e tente de novo |
| O Xcode pede o Metal Toolchain | Execute `xcodebuild -downloadComponent MetalToolchain` |
| O iPhone não abre o app instalado | Em **Ajustes → Geral → VPN e Gerenciamento de Dispositivos**, confie no desenvolvedor. Com conta gratuita, a assinatura vence em 7 dias |
| A API não inicia | Verifique `DATABASE_URL` e se `AUTH_SECRET_KEY` tem pelo menos 32 caracteres |

## Limitações e próximos passos

**O FisioMove ainda não está completo.** Esta versão é o resultado do Projeto Final Integrador 1 (PFI 1). Os pontos abaixo ainda faltam e serão desenvolvidos no Projeto Final Integrador 2 (PFI 2):

- **Contagem automática:** hoje cobre um movimento só (flexão do cotovelo), um lado por vez, com uma regra sem validação clínica.
- **Qualidade do movimento:** o app ainda não avalia a execução nem dá correções.
- **Traduções da biblioteca:** ainda não foram revisadas por um fisioterapeuta.
- **Pontuação:** o servidor já calcula, mas ela ainda não aparece nas telas.
- **Senha do fisioterapeuta:** ainda não dá para recuperar pelo app.
- **Comunicação:** ainda não há chat nem comandos de voz.

O app também não envia fotos nem vídeos. Isso é uma decisão de [privacidade](#privacidade-e-segurança), não uma pendência.

## Documentação e contribuição

| Assunto | Onde |
| --- | --- |
| Índice geral | [`docs/README.md`](docs/README.md) |
| Backend em detalhe | [`backend/README.md`](backend/README.md) |
| Aplicativo em detalhe | [`mobile/README.md`](mobile/README.md) |
| Contratos da API | [`docs/contracts`](docs/contracts/README.md) |
| Estudo da estimativa de pose | [`docs/validation/pose-poc.md`](docs/validation/pose-poc.md) |
| Regras para contribuir | [`AGENTS.md`](AGENTS.md) |

Antes de abrir um pull request, crie uma branch a partir da `main`, rode as verificações acima e use [Conventional Commits](https://www.conventionalcommits.org/pt-br/). Regras clínicas, ângulos e textos de correção não devem ser criados sem especificação profissional.

## Créditos e licenças

Desenvolvido por Luma, Amanda e Kaylany como Projeto Final Integrador (PFI) na UNIFOR. Veja [todas as contribuições](https://github.com/lumab23/fisiomove/graphs/contributors).

- **Exercícios e imagens:** [OpenExerciseBase](https://github.com/OpenExerciseBase/OpenExerciseBase-Database), licença [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br), somente uso não comercial.
- **Fonte:** Atkinson Hyperlegible, licença [SIL OFL](mobile/src/assets/fonts/OFL.txt).

O código do FisioMove ainda não tem uma licença definida.
