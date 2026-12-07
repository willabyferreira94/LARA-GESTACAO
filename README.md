# Minha gestação — versão GitHub (com backup no Google Drive)

Arquivos:
- `index.html` — o app inteiro (uma página só).

Sem o passo 1 abaixo, o app funciona normalmente no aparelho, mas o botão **Entrar com Google (backup)** avisa que ainda não está configurado.

---

## 1. Criar a credencial do Google (uns 10 minutos, feito por você)

1. Acesse https://console.cloud.google.com e entre com **sua** conta Google.
2. Crie um projeto novo chamado **Minha gestação**.
3. Em **APIs e serviços → Biblioteca**, procure **Google Drive API** e clique em **Ativar**.
4. Em **APIs e serviços → Tela de permissão OAuth**:
   - Tipo de usuário: **Externo**.
   - Nome do app: **Minha gestação**. Coloque seu e-mail como contato.
   - Em **Escopos**, adicione apenas `.../auth/drive.file`.
   - Em **Status de publicação**, clique em **Publicar app**. Esse escopo não exige verificação do Google.
   - Ao entrar, o Google mostra um aviso "app não verificado". Ela toca em **Avançado → Continuar**. É normal e seguro, porque o app só enxerga os arquivos que ele mesmo cria.
5. Em **APIs e serviços → Credenciais → Criar credenciais → ID do cliente OAuth**:
   - Tipo de aplicativo: **Aplicativo da Web**.
   - Em **Origens JavaScript autorizadas**, adicione exatamente a origem do seu site, **sem barra no final e sem caminho**:
     `https://SEU-USUARIO.github.io`
   - Clique em **Criar** e copie o **ID do cliente** (termina em `.apps.googleusercontent.com`).

O ID do cliente não é senha. Pode ficar no código público.

## 2. Colocar o ID no app

Abra `index.html`, procure a linha:

```js
const GID='COLE_AQUI_O_ID_DO_CLIENTE.apps.googleusercontent.com';
```

e troque pelo seu ID, entre aspas.

## 3. Criar o repositório no GitHub

1. No GitHub Desktop: **File → New repository** → nome `minha-gestacao`, **público**, marque **Initialize with a README** se quiser.
2. Copie o `index.html` (e este README) para a pasta do repositório.
3. Faça o commit e **Publish repository**.

Repositório público é necessário para o GitHub Pages grátis. Ninguém vê os dados da Lara por isso: os registros ficam no aparelho dela e, com o login, no Drive **dela**.

## 4. Ativar o GitHub Pages

No site github.com, abra o repositório → **Settings → Pages** → em *Source* escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** → **Save**.

Em um ou dois minutos, o endereço aparece:

`https://SEU-USUARIO.github.io/minha-gestacao/`

Confira que esse é o mesmo domínio que você colocou no passo 1.

## 5. Mandar para a Lara

Mande o endereço pelo WhatsApp com este texto:

> Lara, este é o seu "Minha gestação" 💛
> 1. Abra o link no **Safari**: https://SEU-USUARIO.github.io/minha-gestacao/
> 2. Toque em **Compartilhar → Adicionar à Tela de Início → Adicionar**.
> 3. Abra pelo ícone novo. Para guardar uma cópia de tudo no seu Google Drive, toque em **Entrar com Google (backup)** e escolha sua conta.
>
> Seus registros ficam no seu celular. Se você conectar o Google, uma cópia fica numa pasta chamada "Minha gestação - backup" no **seu** Drive. Só você tem acesso.

---

## Como funciona o backup

- Tudo é salvo no celular dela a cada registro.
- Com o Google conectado, o app envia uma cópia para a pasta **"Minha gestação - backup"** no Drive dela, uns 3 segundos depois de cada mudança e quando ela sai da página.
- Em um celular novo, basta tocar em **Entrar com Google (backup)** e os dados voltam.
- Se o login expirar (acontece depois de algumas horas), o app mostra "Toque em Entrar com Google para continuar o backup". Nada se perde: o backup pendente é enviado no próximo toque.
- Apagar um registro vale para todos os aparelhos onde ela entrar.

## Limitações honestas

- Se o celular for desligado ou o Safari for fechado de repente, a última alteração de alguns segundos pode não chegar ao Drive. Ela fica no celular e é enviada na próxima vez que o app for aberto e conectado.
- O login não funciona pelo navegador do WhatsApp. Precisa ser pelo Safari.
- Quem tiver o endereço do site consegue abrir a página, mas não vê nenhum dado: os dados nunca ficam no site, só no aparelho e no Drive dela.
