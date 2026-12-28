# Spectrum Library — Política de privacidade

Atualizada em 28 de dezembro de 2026 · [English](#spectrum-library--privacy-policy)

O Spectrum Library é um gerenciador de conteúdo para PS5. Esta política explica como o aplicativo usa dados do console e da integração opcional com o Google Drive.

## Dados do console e da conta Spectrum

Para organizar a biblioteca, o aplicativo lê dados do perfil local, informações dos jogos instalados, saves e progresso de troféus. Preferências, favoritos, diagnósticos de operação e cópias de segurança locais podem permanecer no console. Quando você escolhe USB, a cópia fica no dispositivo selecionado.

A conta Spectrum para acesso ao serviço é independente da conexão com o Google Drive. Para autenticar o dispositivo e atender solicitações de catálogo e download, os serviços do Spectrum podem receber um identificador específico do aplicativo, dados de sessão, identificação do conteúdo solicitado e dados técnicos da conexão, como o endereço IP.

## Google Drive

A conexão é opcional. Você autoriza o aplicativo diretamente no Google. O Spectrum não recebe sua senha do Google. A permissão solicitada é `drive.file`. O aplicativo cria ou localiza a pasta **Spectrum Library** e trabalha com os arquivos aos quais tem acesso por essa permissão.

- Ao fazer backup, o console envia diretamente ao Google Drive um arquivo com os saves ou o progresso de troféus que você escolheu. A cópia pode conter identificadores do perfil e do jogo, nomes de slots, datas, versões, informações de progresso e dados de integridade.
- Para listar e restaurar backups, o aplicativo consulta identificadores, nomes, tamanhos e informações de integridade dos arquivos. Ele baixa a cópia selecionada para o console e verifica os dados antes de restaurar. Cópias temporárias e de segurança podem ocupar espaço no console.
- A comunicação com o Google usa HTTPS. Para reconectar depois que você fecha o aplicativo, o Spectrum guarda a autorização de renovação e o identificador da pasta de forma criptografada no console, por perfil.

A integração transfere os backups entre seu console e o Google Drive. Ela não publica o conteúdo no GitHub nem o encaminha ao serviço de compartilhamento ou de pagamentos. O Spectrum não vende dados do Google nem os utiliza para publicidade ou treinamento de modelos. O uso e a transferência de dados recebidos das APIs do Google seguem a [Política de dados do usuário dos serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de uso limitado.

## Controle, retenção e exclusão

Em **Configurações → Nuvem → Google Drive → Desconectar**, o aplicativo remove a autorização local e solicita sua revogação ao Google. Se estiver offline, confira e remova o acesso em [Conexões da Conta Google](https://myaccount.google.com/connections).

Os arquivos no Drive permanecem até você excluí-los. Para apagá-los, abra a pasta **Spectrum Library** no Google Drive, exclua as cópias desejadas e remova-as da lixeira para exclusão definitiva. Desconectar a conta ou apagar um arquivo no Drive preserva as cópias existentes no console e no USB. Gerencie essas cópias separadamente no respectivo armazenamento.

Para dúvidas ou pedidos de privacidade, use o contato de suporte exibido na tela de autorização do Google. Evite publicar dados pessoais, códigos de acesso, logs ou backups em páginas públicas.

---

# Spectrum Library — Privacy policy

Last updated December 28, 2026

Spectrum Library is a PS5 content manager. This policy explains how the app handles console data and its optional Google Drive integration.

## Console and Spectrum account data

The app reads local profile information, installed game details, saves and trophy progress to organize your library. Preferences, favorites, operational diagnostics and safety copies may remain on the console. USB backups are stored on the device you select.

Your Spectrum service account is separate from the Google Drive connection. To authenticate the device and respond to catalog and download requests, Spectrum services may receive an app-specific device identifier, session data, requested content identifiers and technical connection data such as IP addresses.

## Google Drive

You choose whether to connect. Google handles authorization directly. Spectrum does not receive your Google password. The app requests the `drive.file` permission to create or find the **Spectrum Library** folder and work with files accessible under that permission.

- When you back up data, the console uploads an archive of your selected saves or trophy progress directly to Google Drive. It may include profile and game identifiers, slot names, dates, versions, progress and integrity information.
- To list and restore backups, the app reads file identifiers, names, sizes and integrity information. It downloads the selected backup to the console and checks the data before restoring. Temporary files and safety copies may use console storage.
- The app connects to Google over HTTPS. To reconnect across sessions, it stores the refresh authorization and folder identifier in encrypted form on the console, separately for each profile.

Backups move between your console and Google Drive. The integration does not publish them to GitHub or send them to community sharing or payment services. Spectrum does not sell Google user data or use it for advertising or model training. Spectrum Library’s use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Control, retention and deletion

Choose **Settings → Cloud → Google Drive → Disconnect** to remove the local authorization and request revocation from Google. If you were offline, review and revoke access through [Google Account connections](https://myaccount.google.com/connections).

Drive backups remain until you delete them. Open **Spectrum Library** in Google Drive, delete the desired backups and remove them from Trash for permanent deletion. Disconnecting or deleting a Drive file leaves existing console and USB copies in place. Manage those separately on their storage devices.

For privacy questions and requests, use the support contact shown on the Google consent screen. Please keep personal information, access codes, logs and backups off public pages.
