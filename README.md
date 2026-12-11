# Conferência de Colagem

App web para conferência de colagem de etiquetas: o operador bipa os itens do pedido, o app confere lote e validade e registra tudo no nome de quem fez. Liberações fora do padrão exigem a senha do supervisor.

- Arquivo único: `index.html` (versão v5.6), sem etapa de build.
- Dados salvos no Firebase (Firestore).

## Publicação no Netlify

O Netlify pode ser ligado a este repositório: em *Add new site → Import an existing project*, escolha o GitHub e este repositório. Não precisa de comando de build e a pasta de publicação é a raiz. A cada alteração enviada para a branch `main`, o site atualiza sozinho.

## Segurança

Não coloque senhas, tokens ou chaves privadas neste repositório. A configuração do Firebase que aparece no `index.html` é pública por natureza (é a identificação do app no navegador); a proteção dos dados fica nas regras do Firestore.
