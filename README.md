# Meu Sistema

App pessoal (PWA) com 4 frentes: **Hábitos** (pontos, ofensiva, saldo diário/mensal e gordura), **Agenda** (prazos, categorias e matriz GUT), **OKRs** do mês e **Diário**.
Funciona offline e salva tudo no próprio celular (localStorage).

## Estrutura da pasta

```
meu-sistema/
├── index.html            # o app inteiro (HTML + CSS + JS)
├── manifest.webmanifest  # nome, cores e ícones do app instalado
├── sw.js                 # modo offline e atualização automática
├── icons/                # ícones (192, 512, apple-touch, favicon)
└── README.md
```

## Publicar no GitHub Pages (grátis)

1. No GitHub, crie um repositório (ex.: `meu-sistema`).
2. Envie **todo o conteúdo** desta pasta para a raiz do repositório (o `index.html` precisa ficar na raiz).
3. Vá em **Settings → Pages**.
4. Em **Source**, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e salve.
5. Em 1 a 2 minutos o app abre em `https://SEU-USUARIO.github.io/meu-sistema/`.

## Instalar no celular

- **iPhone (Safari):** Compartilhar → Adicionar à Tela de Início.
- **Android (Chrome):** menu ⋮ → Instalar app (ou Adicionar à tela inicial).

## Atualizar o app

Edite o `index.html` e envie ao GitHub. Para forçar a atualização nos aparelhos, troque `meu-sistema-v1` por `meu-sistema-v2` no `sw.js`.

## Backup e restauração

Na aba **Diário**, no fim da página, há o bloco **Backup dos dados**:
- **Baixar arquivo:** gera um `.json` com tudo. Guarde no celular ou na nuvem.
- **Copiar dados:** coloca o conteúdo em texto no campo, para copiar e colar.
- **Importar dados:** escolha o arquivo ou cole o texto e confirme. Isso substitui os dados do aparelho.
- Use também para levar os dados da versão do Claude para o GitHub, ou para trocar de celular.
- Faça backup pelo menos uma vez por semana; o app avisa quando passar disso.

## Importante

- Os dados ficam **apenas no navegador do aparelho**. Limpar os dados do site apaga tudo, e não há sincronização entre aparelhos.
- O endereço do GitHub Pages é outro site: dados usados na versão do Claude **não** aparecem nele.
- A notificação das 7h só dispara com o app aberto. Para um lembrete garantido, crie um alarme recorrente no celular.
- O repositório público deixa o código visível (os seus dados não, pois ficam só no celular).
