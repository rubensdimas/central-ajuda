# Central de Ajuda do CREFITO-11: guia da equipe

Este repositório é a fonte da Central de Ajuda publicada no GitBook (gitbook.io). Cada artigo é um arquivo `.md` dentro da pasta da sua categoria. O GitBook não mostra este arquivo nem a pasta `.github`.

## Como editar

Dá para editar de dois jeitos. Os dois chegam ao mesmo lugar.

- **No GitBook** (mais fácil): abra o espaço, clique em **Edit**, altere o texto e faça o **merge** da alteração. O GitBook grava um commit neste repositório.
- **Aqui no Git**: altere o `.md` e faça commit e push na branch `main`. O GitBook atualiza o site em seguida.

Artigo novo pelo Git:

1. Crie `<pasta-da-categoria>/<slug>.md`. O nome do arquivo vira o fim da URL; use letras minúsculas e hífens.
2. Comece o arquivo com:
   ```
   ---
   description: Resumo de uma linha (aparece abaixo do título e na busca)
   status: draft
   origem: FIN-BOL
   ---

   # Título do artigo
   ```
3. Acrescente a linha do artigo em `SUMMARY.md`, na seção da categoria. Página fora do `SUMMARY.md` não aparece no site.
4. Para ligar um artigo a outro, use o caminho do arquivo: `[texto](../certidoes/certidao-positiva-com-efeito-de-negativa.md)`, ou só `[texto](outro-artigo.md)` na mesma pasta.

Os 5 artigos antigos da Central do Chatwoot continuam em `https://chat.crefito.gov.br/hc/guia-do-usuario/articles/...`, e os links para eles são endereços completos.

## Revisão e marcas [REVISAR]

As marcas `[REVISAR]` são pontos que a equipe ainda precisa conferir. Ao concluir a revisão de um artigo, apague as marcas e troque `status: draft` por `status: published`.

O GitHub Action `.github/workflows/revisar.yml` falha se um arquivo com `status: published` ainda tiver `[REVISAR]`.

**Atenção:** o GitBook não conhece o campo `status`. Tudo o que está no `SUMMARY.md` aparece no site, seja rascunho ou não. Por isso, **não publique o espaço no GitBook** (deixe o site sem publicar) enquanto houver artigos com `[REVISAR]`.

## Como o Git Sync funciona

O Git Sync liga o site do GitBook a este repositório, na branch `main`, nos dois sentidos. A estrutura do site (nome, espaço e pasta) fica em `gitbook-docs.yaml`; não mude o campo `key` dele, senão o GitBook cria um espaço novo.

- **GitHub → GitBook:** cada push na `main` atualiza o espaço.
- **GitBook → GitHub:** cada alteração com merge no GitBook vira um commit na `main`, feito pelo GitBook.

Cuidados:

- Antes de editar pelo Git, rode `git pull` para trazer o que foi editado no GitBook.
- Evite editar a mesma página no GitBook e no Git ao mesmo tempo. Se houver conflito, o GitBook mostra um aviso e pede para resolver.
- Ao editar pelo GitBook, ele pode reformatar o Markdown da página (espaços, listas, campos do cabeçalho). Confira no commit se o campo `status` continuou lá.

### Ligar o GitBook pela primeira vez

1. Crie a conta e uma organização no [GitBook](https://app.gitbook.com) e um espaço novo, vazio.
2. No espaço, abra **Configure** (ou **Integrations → Git Sync**), escolha **GitHub**, autorize o app do GitBook só neste repositório e selecione a branch `main`.
3. Na primeira sincronização, escolha a direção **GitHub → GitBook**, para o conteúdo daqui ir para o espaço vazio.
4. Confira as páginas. Publique o site só depois da revisão.

## Domínio próprio (ajuda.crefito11.gov.br)

Por enquanto o site fica num endereço do gitbook.io. O plano grátis não aceita domínio próprio; é preciso um plano pago do GitBook.

Quando houver plano pago:

1. No GitBook, abra as configurações do site, em **Domain and URL** (ou **Custom domain**), e informe `ajuda.crefito11.gov.br`. O GitBook mostra o destino do CNAME.
2. No DNS de `crefito11.gov.br`, troque o `CNAME` de `ajuda`, que hoje aponta para `chat.crefito.gov.br`, para o destino informado pelo GitBook.
3. Aguarde a propagação. O GitBook emite o certificado HTTPS sozinho.
4. Se o portal do Chatwoot estiver com `ajuda.crefito11.gov.br` como domínio personalizado, apague esse campo lá, em **Central de Ajuda > Guia do usuário > Configurações**.
