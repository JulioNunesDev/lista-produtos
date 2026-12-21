# Lista de Produtos — sincronizada nos dois celulares

Site/PWA mobile-first de lista de produtos (nome, preço, plataforma, link e foto),
com filtros **A comprar / Comprados / Todos**. Quem abrir o link vê a mesma lista:
marcou **Comprei** num celular, aparece comprado no outro.

> ⚠️ Quem tiver o link consegue ver e mexer na lista. Mande só pra pessoa certa.

## Como funciona

- **Site:** arquivos estáticos neste repositório, publicados no GitHub Pages.
- **Banco compartilhado:** Supabase (gratuito), tabela `products`.
- **Sincronização:** o app lê/grava no Supabase via REST, escuta mudanças em
  tempo real (realtime) e ainda confere a cada 4 segundos (polling) como reserva.
- **Seed:** na primeira abertura, se a tabela estiver vazia, entram os 29 itens
  da Shopee (total com preço: **R$ 1.525,87**; o porta-alho entra sem preço).
- **Sem config preenchida** (`config.js` com placeholders), o site abre em
  **modo local de demonstração**, com aviso na tela e sem sincronizar.

## Passo 1 — Criar o banco no Supabase (gratuito)

1. Entre em https://supabase.com e crie uma conta (pode ser com o GitHub).
2. **New project**: nome `lista-produtos`, senha do banco forte (guarde no
   gerenciador de senhas; ela **não** vai no site), região mais perto (ex.: São Paulo).
3. Abra **SQL Editor**, cole o SQL abaixo inteiro e clique em **Run**:

```sql
-- Tabela da lista
create table if not exists public.products (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  price numeric(10,2),
  platform text default '',
  url text default '',
  photo_url text default '',
  note text default '',
  bought boolean not null default false,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- Atualiza updated_at sozinho
create or replace function public.set_updated_at()
returns trigger language plpgsql as $$
begin
  new.updated_at = now();
  return new;
end;
$$;

drop trigger if exists products_set_updated_at on public.products;
create trigger products_set_updated_at
  before update on public.products
  for each row execute function public.set_updated_at();

-- Segurança: RLS ligado; a chave anon só mexe nesta tabela
alter table public.products enable row level security;

drop policy if exists "anon pode ler" on public.products;
create policy "anon pode ler"
  on public.products for select
  to anon using (true);

drop policy if exists "anon pode inserir" on public.products;
create policy "anon pode inserir"
  on public.products for insert
  to anon with check (true);

drop policy if exists "anon pode atualizar" on public.products;
create policy "anon pode atualizar"
  on public.products for update
  to anon using (true) with check (true);

drop policy if exists "anon pode excluir" on public.products;
create policy "anon pode excluir"
  on public.products for delete
  to anon using (true);

-- Realtime: avisa os celulares quando a lista muda
alter publication supabase_realtime add table public.products;
```

> Se a última linha der erro dizendo que a tabela já está na publicação,
> ignore — significa que o realtime já estava ligado.

4. Vá em **Project Settings > API** e copie:
   - **Project URL** (ex.: `https://abcdefgh.supabase.co`)
   - **anon public** key (a chave pública; **nunca** a `service_role`)

## Passo 2 — Ligar o site ao banco

Edite `config.js` e troque os placeholders:

```js
window.LISTA_CONFIG = {
  SUPABASE_URL: "https://abcdefgh.supabase.co",
  SUPABASE_ANON_KEY: "cole-a-chave-anon-aqui"
};
```

Faça commit e push. A chave anon é pública por desenho — quem protege os
dados são as policies acima, e elas só liberam a tabela `products`.

## Passo 3 — Publicar no GitHub Pages

1. Suba todos os arquivos deste projeto para a branch `main` do repositório
   público `JulioNunesDev/lista-produtos` (index.html na raiz).
2. No GitHub: **Settings > Pages**.
3. Em **Build and deployment > Source**, escolha **Deploy from a branch**.
4. Branch: `main`, pasta: `/ (root)`. Salve.
5. Aguarde 1–2 minutos. O link fica:
   **https://julionunesdev.github.io/lista-produtos/**

Todos os caminhos do site são relativos, então funciona nesse endereço
(com o `/lista-produtos/` no caminho) e o PWA instala com o escopo certo.

## Passo 4 — Instalar nos celulares

1. Abra o link no **Chrome** do celular.
2. Toque em **Instalar no celular** no topo da lista
   (ou menu ⋮ > **Instalar app** / **Adicionar à tela inicial**).
3. Mande o mesmo link pra outra pessoa repetir no celular dela.

## Limites honestos

- **Reconhecimento pelo link:** plataforma sai do domínio; nome e preço saem do
  texto de compartilhar da loja ou do nome no endereço (slug); a foto só vem
  quando a loja libera a leitura da página. Shopee e Mercado Livre costumam
  bloquear leitura automática de link curto puro — nesse caso o item entra
  mesmo assim, sinalizado, e dá pra completar em **Editar**. Preço nunca é inventado.
  Dica: compartilhar pelo app da loja (texto + link) reconhece melhor.
- **Acesso:** sem login, por desenho — o link é a chave. Qualquer pessoa com o
  link pode adicionar, editar e excluir itens.
- **Supabase gratuito:** o projeto pode pausar após um tempo sem uso; se a lista
  parar de sincronizar, entre no painel do Supabase e reative o projeto.
- **Offline:** o app abre offline (service worker), mas sincronizar precisa de internet.
