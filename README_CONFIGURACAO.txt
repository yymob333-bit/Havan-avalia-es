# Backend de avaliações Havan Catanduva — Firebase Firestore

O HTML foi adaptado para ler e publicar avaliações em um banco compartilhado, com atualização em tempo real. Ainda é necessário ligar o site ao seu projeto Firebase; não é possível publicar no banco sem as chaves da sua conta.

## Configuração
1. Entre em https://console.firebase.google.com/ e crie um projeto.
2. No projeto, abra **Firestore Database** > **Criar banco de dados**. Para a localização, escolha uma região próxima, como `southamerica-east1` (São Paulo), se estiver disponível.
3. Abra **Configurações do projeto** > **Seus apps** > adicionar app Web (`</>`). Copie o objeto `firebaseConfig`.
4. No `index.html`, substitua os valores `COLE_SUA_API_KEY`, `SEU_PROJETO.firebaseapp.com`, `SEU_PROJECT_ID`, `SEU_SENDER_ID` e `SEU_APP_ID` pelos valores reais.
5. No Firestore, abra **Regras** e cole o conteúdo de `firestore.rules`. Clique em **Publicar**.
6. Hospede o `index.html` em HTTPS (GitHub Pages, Firebase Hosting ou outro host).
7. Abra o site publicado em outro aparelho e envie uma avaliação para conferir se ela aparece em ambos.

## O que o backend faz
- Guarda avaliações na coleção `reviews`.
- Compartilha notas, comentários, tema e data com todos os visitantes.
- Atualiza a lista e média em tempo real.
- Regras permitem leitura e criação com validação dos campos; bloqueiam edição e exclusão anônimas.

## Limitações e proteção
- Sem login, não é possível garantir que uma avaliação veio de uma pessoa única; visitantes podem enviar várias.
- Regras básicas não bloqueiam spam sofisticado. Para um site público robusto, acrescente Firebase App Check, moderação/admin e/ou autenticação, além de limites anti-spam.
- Não é um canal oficial da Havan. Não colete dados pessoais desnecessários.
- O Firebase pode exigir configuração de faturamento em recursos avançados; Firestore tem plano gratuito com limites.
