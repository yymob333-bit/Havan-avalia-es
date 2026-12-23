Havan Avaliações — configuração Firebase

Projeto Firebase: havan-c7aa4
App web: havan-avaliacoes-web
Firestore: Standard, southamerica-east1 (São Paulo)
Coleção: reviews

Arquivos
- index.html: site responsivo ligado ao Firestore e atualizações em tempo real.
- firestore.rules: permite leitura pública e criação validada; bloqueia update/delete.
- README.md: visão geral e observações de segurança.

Ativação das avaliações
Concluída. firestore.rules está publicado no Console Firebase. O site permite leitura pública e criação pública de avaliações que respeitem os campos e limites das regras. Nomes/apelidos e comentários ficam visíveis a qualquer visitante. Sem autenticação não há garantia de uma avaliação por pessoa nem proteção completa contra spam. Visitantes não podem editar ou excluir documentos.

Configuração cliente
A configuração web Firebase já está incluída em index.html. ApiKey e appId são identificadores públicos do SDK do Firebase; não são chaves de conta de serviço. Nunca publique chave privada ou arquivo de credenciais de administrador.

Hospedagem
Publicado no Firebase Hosting: https://havan-c7aa4.web.app
O projeto está no plano Spark. Não configure backups programados pagos.

Este é um espaço independente, não operado nem endossado pela Havan. Evite coletar dados pessoais desnecessários.

