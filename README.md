# Agendamentos das Salas de Reunião

Site de agendamento das salas **Sala de Reunião 1** e **Sala mente em produção**, com visão por dia e sincronização em tempo real entre todos que abrirem o link. Os dados ficam no **Firebase Firestore** e cada pessoa entra automaticamente com **login anônimo** (ninguém precisa criar conta).

- **Azul**: agendado
- **Vermelho listrado**: horário de prioridade (travado, ninguém agenda por cima)
- **Preto**: duplicidade (mesma sala, dia e horário) ou reserva por cima de uma prioridade

## O que tem nesta pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site inteiro (HTML, CSS e JavaScript). O `firebaseConfig` do projeto `agenda-salas-fc65d` já está no topo do `<script>`. |
| `firestore.rules` | Regras de segurança para colar no Console do Firebase. |
| `README.md` | Este guia. |

O site usa o Firebase Web SDK modular 10.14.1, carregado da CDN oficial do Google (`www.gstatic.com`). Não há build nem dependências para instalar.

---

## 1. Configurar o Firebase (uma vez)

No [Console do Firebase](https://console.firebase.google.com/), projeto **agenda-salas-fc65d**:

1. **Criar o banco**: no menu lateral, *Firestore Database → Criar banco de dados* → **modo de produção** → local `southamerica-east1 (São Paulo)`.
2. **Ativar o login anônimo**: no menu lateral, *Authentication → Método de login (Sign-in method) → Anônimo → Ativar → Salvar*.
3. **Publicar as regras**: *Firestore Database → Regras* → apague tudo → cole o conteúdo de `firestore.rules` → **Publicar**. Se houver erro, o console mostra a linha.
4. **Domínio do GitHub Pages**: *Authentication → Configurações → Domínios autorizados → Adicionar domínio* → `SEU-USUARIO.github.io`.

> As chaves do `firebaseConfig` não são senha: elas só identificam o projeto. Quem protege os dados são as regras do passo 3. Para usar outro projeto, troque o objeto `firebaseConfig` no topo do `index.html` (*Configurações do projeto → Seus apps → app Web*).

## 2. Publicar no GitHub Pages

1. No GitHub, crie um repositório (por exemplo, `agenda-salas`). No plano gratuito, o Pages exige repositório **público**.
2. *Add file → Upload files* → envie `index.html`, `firestore.rules` e `README.md` → **Commit changes**.
   Pelo terminal, o equivalente é:
   ```bash
   git init
   git add index.html firestore.rules README.md
   git commit -m "Agendamentos das Salas de Reunião"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/agenda-salas.git
   git push -u origin main
   ```
3. *Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save*.
4. Em 1 a 2 minutos, o site fica em `https://SEU-USUARIO.github.io/agenda-salas/`.

## 3. Primeiro acesso (faça isso antes de divulgar o link)

1. Abra o site e clique em **Configurar sistema de agendamento**. Como ainda não existe senha, aparece direto **"Primeiro acesso: crie a senha de administrador"**. Preencha seu nome e a senha (mínimo de 6 caracteres) e clique em **Criar senha e entrar**.
   **Atenção:** quem criar a senha primeiro vira administrador. Por isso, crie logo depois de publicar.
2. Na mesma tela, em **Importar planilha**, escolha o `.xlsx` da agenda e clique em **Importar**. O site lê as reservas e os horários fixos do aviso no topo da planilha. Importar de novo atualiza o que já existe, sem duplicar.
   - Por padrão, entram só as salas ativas (Sala de Reunião 1 e Sala mente em produção). As linhas "Mente em Produção 1" e "Mente em Produção 2" entram na Sala mente em produção.
   - Linhas de salas que não estão na lista, como a antiga **Sala de Reunião 0**, são **ignoradas**, e a coluna não volta para a agenda. O resumo mostra quantas linhas foram ignoradas antes de você confirmar.
   - Só marque **Usar as salas da planilha** se quiser trocar a lista de salas pela da planilha. Isso traz de volta as salas removidas.
   Os dados da versão que rodava dentro do Claude **não passam sozinhos** para o Firebase: importe a planilha aqui. Reservas feitas direto na versão antiga depois da última importação precisam ser cadastradas de novo.
3. Confira salas, ordem, horário de funcionamento e prioridades, e clique em **Salvar configurações**.
4. Passe a senha só para quem vai administrar e o link para todo mundo.

## Uso no dia a dia

- **Qualquer pessoa**: abre o link, clica num horário livre, preenche *Pauta, Responsável e Empresa* e clica em **Agendar**. Só consegue cancelar o que ela mesma marcou, no mesmo navegador.
- **Administrador** (entrou com a senha): configura salas, ordem, funcionamento e prioridades (datas específicas ou semanais), importa a planilha, cancela reservas de qualquer pessoa e vê o **Histórico de alterações**.
  - O navegador continua como administrador até você clicar em **Sair e bloquear**.
  - **Trocar senha** tira o modo administrador de todos os outros computadores, que vão precisar da senha nova.
- **Histórico**: registra quem agendou, cancelou, mudou configurações, importou a planilha, errou a senha ou teve erro ao salvar, com data, hora e motivo. Ninguém consegue editar nem apagar o histórico.

## O que as regras de segurança garantem

- Só quem entrou (login anônimo automático) lê ou grava qualquer coisa.
- **Configurações** (`config/settings`): só administrador altera.
- **Senha**: nunca é gravada. O navegador gera uma chave a partir dela (PBKDF2 com 150.000 repetições) e a chave vira o id de um documento em `adminKeys/`, que ninguém consegue ler nem listar. Para virar administrador, o navegador grava `admins/{seu uid}` com essa chave, e as regras só aceitam se ela existir. Senha errada é recusada pelo próprio Firebase, não só pela tela.
- **Reservas**: campos e horários são validados. Quem não é administrador só cria reservas em nome próprio, e cada reserva nova precisa avançar o contador `locks/{data}_{sala}` na mesma transação. Assim, duas pessoas que tentam o mesmo horário ao mesmo tempo não conseguem gravar as duas: a segunda transação falha, o site relê a agenda e mostra o horário como ocupado.
- **Cancelar**: só quem marcou ou administrador.
- **Histórico** (`logs/`): só administrador lê. Só é possível incluir, nunca editar ou apagar.

**Limites deste modelo (sem login):**
- Quem tiver o link consegue ver a agenda e agendar. É assim por definição, porque não há login.
- A "dona" de uma reserva é o navegador em que ela foi feita. Se a pessoa limpar os dados do navegador ou trocar de computador, só um administrador consegue cancelar aquela reserva.
- Os horários de prioridade e a checagem de duplicidade são aplicados pelo site. As regras garantem a ordem das gravações, mas não leem a agenda inteira. Se alguém gravar uma reserva duplicada mexendo no código pelo navegador, ela aparece em **preto** para o administrador resolver.
- **Opcional, recomendado:** no [Google Cloud Console](https://console.cloud.google.com/apis/credentials) do projeto, edite a *Browser key* → *Restrições de aplicativo: Referenciadores HTTP* → adicione `https://SEU-USUARIO.github.io/*` e `https://agenda-salas-fc65d.firebaseapp.com/*`. Para ainda mais proteção, ative o *App Check* no Firebase.

## Esqueci a senha

Console do Firebase → *Firestore Database → Dados* → apague o documento `config/lock` (se quiser, apague também as coleções `adminKeys` e `admins`). Depois abra o site e faça o **primeiro acesso** de novo. As reservas e configurações não são afetadas.

## Testar no computador antes de publicar

Abra um servidor local na pasta (o login do Firebase não funciona abrindo o arquivo direto com `file://`):

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

`localhost` já vem na lista de domínios autorizados do Firebase.

## Problemas comuns

| Mensagem no rodapé da página | O que fazer |
|---|---|
| "O login anônimo não está ativado no Firebase" | Passo 1.2. |
| "Não foi possível ler as configurações (permission-denied)" | As regras não foram publicadas (passo 1.3). |
| "Não foi possível ler as configurações" com outro código | Confira se o Firestore foi criado (passo 1.1). |
| "Não foi possível entrar no sistema (auth/unauthorized-domain…)" | Adicione o domínio do GitHub Pages (passo 1.4). |
| "Não foi possível carregar o Firebase" | Sem internet ou a rede bloqueia `www.gstatic.com`. |
| "Sem permissão para isso" ao salvar configurações | Entre em *Configurar sistema de agendamento* com a senha. |
| O site não mudou depois do commit | O GitHub Pages leva 1 a 2 minutos. Recarregue com Ctrl+F5. |

**Cota gratuita (plano Spark):** 50 mil leituras e 20 mil gravações por dia. Cada visita lê as reservas da semana aberta, o que cabe com folga no uso de uma empresa.

## Estrutura dos dados no Firestore

| Caminho | Conteúdo |
|---|---|
| `config/settings` | Salas (ordem e nomes), funcionamento, intervalo, dias e prioridades |
| `config/lock` | Salt, repetições e versão da senha (nunca a senha) |
| `adminKeys/{chave}` | Chave derivada da senha (não legível) |
| `admins/{uid}` | Navegadores que provaram a senha atual |
| `days/{AAAA-MM-DD}/bookings/{id}` | Reservas: `room, start, end, title, resp, emp, owner, created` |
| `locks/{AAAA-MM-DD}_{sala}` | Contador usado na transação contra duplicidade |
| `logs/{AAAA-MM-DD}/items/{id}` | Histórico: `at, day, by, byName, act, ok, text` |
