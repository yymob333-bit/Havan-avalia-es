# Avaliações Havan Catanduva

Site independente para compartilhar experiências de visita à loja Havan de Catanduva. O app usa Firebase Cloud Firestore para armazenar e atualizar avaliações em tempo real.

## Estrutura

- `index.html`: interface responsiva e integração cliente do Firestore.
- `firestore.rules`: validação dos campos de avaliação e bloqueio de edição e exclusão por visitantes.
- `firebase.json` e `.firebaserc`: configuração de hospedagem e projeto padrão para Firebase CLI.
- Projeto Firebase: `havan-c7aa4`.
- Banco: Cloud Firestore Standard, região `southamerica-east1` (São Paulo).
- Coleção: `reviews`.

## Publicação

O site é estático e pode ser hospedado no Firebase Hosting. A configuração web do Firebase está no HTML; a chave de API e o identificador do app são identificadores públicos do SDK cliente. Não coloque chaves de conta de serviço no site.

Antes de aceitar avaliações reais, publique as regras de `firestore.rules` no projeto Havan. As regras permitem leitura pública e envio público validado, pois o site não tem autenticação. Visitantes não podem editar nem apagar avaliações. Isso não identifica usuários únicos nem impede spam sofisticado; adicione Firebase App Check, autenticação e moderação antes de divulgar em grande escala.

## Observação

Este é um espaço independente e não é operado nem endossado pela Havan.

