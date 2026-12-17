# GROUP BRITTO FPS BOOST

Menu de otimização de FPS para FiveM, de **uso livre** (sem licença, sem chave, sem API), compatível com
**Creative, vRPex, vRP / vRP Extended, QBCore, ESX** e bases derivadas (ou standalone).

> **Transparência:** o script altera apenas configurações **locais do cliente**. O ganho de FPS depende do PC,
> das configurações do GTA e da base do servidor, e **não é garantido**. Tudo pode ser restaurado pelo botão
> **Restaurar tudo**.

## Sumário
1. [Instalação](#1-instalação)
2. [Privacidade: o que o jogador vê](#2-privacidade-o-que-o-jogador-vê)
3. [Dono da cidade (aba Sobre)](#3-dono-da-cidade-aba-sobre)
4. [Configuração](#4-configuração-configlua)
5. [Cada framework](#5-cada-framework)
6. [Personalizar o menu e trocar a logo](#6-personalizar-o-menu-e-trocar-a-logo)
7. [Adicionar novas otimizações](#7-adicionar-novas-otimizações)
8. [O que o script faz (e não faz)](#8-o-que-o-script-faz-e-não-faz)
9. [Segurança](#9-segurança)
10. [Erros comuns](#10-erros-comuns)
11. [Atualizar o produto](#11-atualizar-o-produto)

---

## 1. Instalação
1. Copie a pasta `groupbritto_fpsboost` para `resources/`.
2. No `server.cfg`, adicione **depois** da sua base (vrp/creative/qb-core/es_extended):
   ```cfg
   ensure groupbritto_fpsboost
   ```
3. Reinicie o servidor (ou `ensure groupbritto_fpsboost` no console).
4. No jogo: tecla **F7** (configurável) ou comando **/fpsboost**.

## 2. Privacidade: o que o jogador vê
O jogador **não vê** framework, status de autenticação nem nada técnico: o menu dele só tem Início (FPS e botões),
Opções, Presets e Guia. Framework, status e informações do produto ficam na aba **Sobre**, só para o dono.

Para quem administra, ao iniciar a cidade aparece no **console do servidor**:
`Group Britto - Autenticado com sucesso!!` (junto da base detectada). **Não aparece no F8 dos jogadores.**
Não há verificação de licença: é só uma mensagem de identificação do produto. O texto pode ser trocado em
`server/main.lua` (linha com `Autenticado com sucesso!!`).

## 3. Dono da cidade (aba Sobre)
A aba **Sobre** (framework detectado, status e informações do produto) aparece **somente para o dono da cidade**. Configure em
`config.server.lua`:

```lua
ServerConfig.Owner = {
    Permissions = { 'Admin', 'admin.permissao' },   -- grupos/permissões da SUA base
    Ace         = 'groupbritto.owner',              -- opcional
    Identifiers = { 'license:abc123...' },          -- opcional
    CustomCheck = nil,                              -- opcional (função própria)
}
```
Basta **uma** regra ser verdadeira. A checagem é feita no servidor e refeita sempre que o jogador abre o menu.

| Base | O que `Permissions` verifica |
|---|---|
| Creative | `vRP.HasGroup(passaporte, perm)` e `vRP.HasPermission` |
| vRPex / vRP | `vRP.hasPermission(user_id, perm)` e `vRP.hasGroup` |
| QBCore | `QBCore.Functions.HasPermission(src, perm)` (ex.: `'god'`) |
| ESX | grupo do jogador (ex.: `'superadmin'`) |

Use `PermissionsByFramework = { qbcore = {'god'}, esx = {'superadmin'} }` para listas diferentes por base.

**Bases vRP (importante):** para ler grupos/permissões, o script precisa acessar o `vRP` da sua base. Descomente
no `fxmanifest.lua` a linha do utils que existe na **sua** base (`@vrp/lib/utils.lua` ou `@vrp/lib/Utils.lua`).
Se o script não conseguir, o console mostra um **AVISO** ao iniciar. Alternativas que não dependem disso:
ACE, `Identifiers` ou `CustomCheck`. Exemplo (Creative):
```lua
CustomCheck = function(src)
    local passport = vRP.Passport(src)
    return passport and vRP.HasGroup(passport, 'Admin') or false
end,
```
> Cada base é personalizada de um jeito. Teste com seu usuário e, se não reconhecer, use `CustomCheck`.

## 4. Configuração (`config.lua`)
| Opção | O que faz |
|---|---|
| `Config.Key` / `Config.Command` | Tecla (padrão F7; o jogador pode remapear nas configurações do FiveM) e comando |
| `Config.Product` | Nome, versão e suporte exibido |
| `Config.Framework` | `'auto'` ou `'creative'`, `'vrpex'`, `'vrp'`, `'qbcore'`, `'esx'`, `'standalone'` |
| `Config.Detection` | Padrões de nome de resource para detectar bases personalizadas |
| `Config.Options` | Lista de opções (texto, ganho estimado, perda visual) |
| `Config.Presets` | LEVE / PERFORMANCE / EXTREME e as opções de cada um |
| `Config.Tuning` | Valores finos (LOD, sombras, intervalos de limpeza…) |
| `Config.Defaults` | Valores iniciais e `autoApplyOnJoin` |

As preferências de cada jogador são salvas no próprio computador (KVP do FiveM) e reaplicadas ao entrar, depois
que o personagem carrega. Não precisa de banco de dados.

`config.server.lua` (só servidor): limite de eventos, política de abuso e **dono da cidade**.

## 5. Cada framework
- **Detecção automática** pelos resources iniciados: QBCore (`qb-core`/`qbx_core`), ESX (`es_extended`),
  Creative (`creative*`), vRPex (`vrpex*`), vRP (`vrp`, `vrp_*`).
- **Base com outro nome?** Acrescente o padrão em `Config.Detection` ou fixe em `Config.Framework`.
- O FPS BOOST **não depende** da base: sem framework ele funciona como standalone. A base só influencia a
  checagem de dono e o momento de aplicar as preferências (QBCore/ESX esperam o personagem carregar).
- O script **não altera arquivos da base** e não cria dependências.

## 6. Personalizar o menu e trocar a logo
- **Logo:** substitua `html/assets/logo.png` (PNG quadrado, ~256×256; aparece como avatar arredondado).
- **Fonte:** `html/assets/fonts/GoldyBurst.ttf` (Goldy Burst), usada em títulos, botões e números. Os textos longos
  usam uma fonte comum para ficar legível. Para trocar, mude o `@font-face` no fim de `html/style.css`.
  > Confirme que a licença da fonte permite uso comercial antes de vender o produto.
- **Cores (tema Black & Mint):** variáveis no topo de `html/style.css` (`--blue` = menta, `--neon` = menta clara, `--bg`).
- **Textos das opções e presets:** `config.lua`. **Frases do menu:** `html/script.js`.
- **Pré-visualizar no navegador:** abra `html/index.html` (usa a simulação da pasta `dev/`). Os botões
  *Ver como dono / jogador* mostram a aba Sobre aparecendo e sumindo. A pasta `dev/` não é carregada no jogo.

## 7. Adicionar novas otimizações
1. Em `config.lua`, inclua em `Config.Options`:
   ```lua
   { id = 'minha_opcao', category = 'graphics', scope = 'graphic', impact = 'low', visual = 'none',
     label = 'Nome amigável', desc = 'O que faz, em linguagem simples.' },
   ```
2. Em `client/optimizations.lua`, registre o comportamento:
   ```lua
   Opt.Define('minha_opcao', {
       requires = { 'NomeDaNative' },                  -- se não existir no build, a opção fica "indisponível"
       enable   = function() native('NomeDaNative', true) end,
       disable  = function() native('NomeDaNative', false) end,
       -- frame = function() ... end,                  -- só se a native for "ThisFrame" (roda todo frame)
       -- periodic = { interval = 5000, fn = function() ... end },
   })
   ```
3. Inclua o `id` nos presets desejados. Use **apenas natives documentadas** e **guarde o valor original**
   para restaurar no `disable`.

## 8. O que o script faz (e não faz)
**Faz (local, no seu cliente):** sombras mais leves, menos detalhe de LOD, sem decals, sem luzes distantes de
veículos, sem sombras de cordas, menos memória de modelos (ped/veículo), chuva/vento/nuvens visuais reduzidos,
população de fundo reduzida, limpeza periódica de partículas/decals, monitor de FPS e de memória do próprio script.

**Não faz:** reflexos, qualidade de água/grama/vegetação, MSAA, tessellation e pós-processamento — o FiveM
**não permite** alterar isso por script. Estão na aba **Guia** como ajustes manuais do GTA V. Clima, neblina,
NPCs de scripts, props e MLOs dependem do servidor.
Também não mexe em HUD, marcadores, colisões ou empregos.

## 9. Segurança
- Eventos de rede com **rate limit** e política de abuso (`log`/`kick`) em `config.server.lua`.
- A permissão de dono é decidida só pelo servidor.
- Sem threads ociosas: `Wait(0)` só existe enquanto uma opção "por frame" está ligada.
- Não há chave, licença nem segredo no client ou na NUI.

## 10. Erros comuns
| Sintoma | Causa / solução |
|---|---|
| Aba Sobre não aparece para você | Não foi reconhecido como dono: ajuste `ServerConfig.Owner` (seção 3) |
| Aviso "não consegui acessar o vRP" | Descomente a linha do utils no `fxmanifest.lua` ou use `CustomCheck`/Ace |
| Base não detectada (Standalone) | Ajuste `Config.Detection` ou `Config.Framework` |
| Opção "Indisponível neste jogo" | A native não existe nesse build do cliente; é ignorada com segurança |
| Chuva/nuvens voltam sozinhas | Script de clima do servidor sobrescreve; o script reaplica a cada ~2 s |
| Mensagem de autenticação não aparece | Ela aparece só no console do servidor, no start; confira se o resource iniciou (`ensure groupbritto_fpsboost`) |

## 11. Atualizar o produto
1. Faça backup de `config.lua` e `config.server.lua`.
2. Substitua os demais arquivos pelos da nova versão e mantenha suas configurações.
3. Atualize `Config.Product.Version` e rode `restart groupbritto_fpsboost`.

---
**GROUP BRITTO** · Suporte: [Discord](https://discord.gg/Uyg7GrT8Tu)
