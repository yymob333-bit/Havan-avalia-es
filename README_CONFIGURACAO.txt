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
O banco foi criado em modo produção, portanto está fechado por padrão. Para ativar os envios e a leitura no site, publique firestore.rules no Console Firebase > Firestore Database > Regras. A publicação libera leitura pública das avaliações e criação pública de avaliações que respeitem os campos e limites das regras. Nomes/apelidos e comentários ficam visíveis a qualquer visitante. Sem autenticação não há garantia de uma avaliação por pessoa nem proteção completa contra spam. Visitantes não podem editar ou excluir documentos.

Configuração cliente
A configuração web Firebase já está incluída em index.html. ApiKey e appId são identificadores públicos do SDK do Firebase; não são chaves de conta de serviço. Nunca publique chave privada ou arquivo de credenciais de administrador.

Hospedagem
O repositório contém um site estático pronto para GitHub Pages ou Firebase Hosting, mas esta etapa não habilitou hospedagem pública. Depois de habilitar o Firebase Hosting, defina a pasta pública como . (raiz) e publique index.html. O projeto está no plano Spark. Não configure backups programados pagos.

Este é um espaço independente, não operado nem endossado pela Havan. Evite coletar dados pessoais desnecessários.

