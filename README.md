# Inglês de Bordo

Curso de inglês do A1 ao C2 para adultos, com foco em viagens. Funciona como site e como **aplicativo instalável (PWA)** no celular (Android e iPhone) e no notebook (Chrome ou Edge), inclusive sem internet depois da primeira abertura.

A estrutura segue a metodologia do [FreeLingo](https://freelingo.app): nivelamento adaptativo, plano de 4 a 16 semanas por unidades, lições por tipo (gramática, vocabulário, escuta, leitura, escrita e revisão), revisão espaçada SM-2, jogos (Detetive de Erros, Ordem das Frases, Pares de Vocabulário), situações de viagem e teste de fim de nível. Por cima disso: Taxonomia de Bloom, Método Feynman e modelo 70/20/10.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro (conteúdo, telas e lógica) |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado |
| `sw.js` | Guarda os arquivos para funcionar offline |
| `icons/`, `favicon.png` | Ícones do app |
| `vercel.json` | Cabeçalhos para o Vercel servir o `sw.js` e o manifesto corretamente |

## Publicar (GitHub + Vercel)

1. No GitHub (conta `fdahmsb-prog`), crie o repositório **ingles-de-bordo** (público ou privado).
2. Clique em **uploading an existing file**, arraste todos os arquivos e a pasta `icons` desta pasta e clique em **Commit changes**.
3. No Vercel: **Add New → Project → Import** o repositório `ingles-de-bordo`. Framework: **Other**. Não precisa de comando de build. Clique em **Deploy**.
4. Abra o endereço `https://ingles-de-bordo.vercel.app` (ou o que o Vercel mostrar).

Pelo terminal, se preferir:

```bash
cd ingles-de-bordo
git init && git add . && git commit -m "Inglês de Bordo: primeira versão"
git branch -M main
git remote add origin https://github.com/fdahmsb-prog/ingles-de-bordo.git
git push -u origin main
```

## Instalar como app

- **Android (Chrome):** abra o endereço, toque em **Instalar app** no topo (ou menu ⋮ → Instalar app).
- **iPhone/iPad (Safari):** Compartilhar → **Adicionar à Tela de Início**.
- **Notebook (Chrome/Edge):** ícone de instalar no fim da barra de endereço, ou o botão **Instalar app** no topo.

## Atualizar

Edite o `index.html` e envie ao GitHub; o Vercel publica sozinho. Ao mudar arquivos, troque `idb-v1` por `idb-v2` (e assim por diante) na primeira linha de `sw.js`, para que os aparelhos baixem a versão nova.

O progresso de cada aluno fica salvo no próprio aparelho (localStorage).
