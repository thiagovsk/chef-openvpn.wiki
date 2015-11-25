Existem vários métodos para gerenciar os arquivos do cliente, mas o mais fácil usa um _perfil unificado_. Isto é feito modificando o arquivo de modelo client.ovpn para incluir o CA do servidor, e certificado do cliente e sua chave. Uma vez feito, somente o perfil client.ovpn precisa ser importado para o aplicativo OpenVPN do cliente.

Vamos criar um perfil único para o nosso dispositivo `client1` no mesmo **computador local** onde baixamos todos os arquivos do cliente. Este computador local pode ser o cliente ou apenas uma local para editar os arquivos de autenticação. O arquivo de modelo `client.ovpn` original deve ser duplicado e renomeado

**Nota:** O nome do seu client.ovpn duplicado não precisa estar relacionada com o dispositivo do cliente. O aplicativo OpenVPN do lado do cliente usará o nome do arquivo como um identificador para a conexão VPN em si. Em vez disso, você deve duplicar `client.ovpn` com o nome que você deseja identificar seu computador. Por exemplo: `work.ovpn` será identificado como trabalho, `school.ovpn` como a escola etc.

Neste tutorial, vamos nomear a conexão VPN `FRC` então `FRC.ovpn` será o nome do arquivo referenciado a partir deste ponto. Uma vez renomeado, devemos abrir `FRC.ovpn` em um editor de texto.

A primeira área a ser editada é o endereço IP do seu servidor. Perto do topo do arquivo, alterar a linha contendo `ip-do-servidor` para refletir IP do seu VPN.

    # The hostname/IP and port of the server.
    # You can have multiple remote entries
    # to load balance between the servers.
    remoto ip-do-servidor 443

Em seguida, encontrar o texto mostrado abaixo e descomentar o usuário `nobody` e grupo `nogroup`, tal como fizemos no `server.conf` no primeiro passo. Este trecho deve ser parecer como este quando terminar:

    # Downgrade privileges after initialization (non-Windows only)
    user nobody
    group nogroup

A trecho abaixo precisa que essas três linhas sejam comentadas para que possamos incluir o certificado e a chave diretamente no arquivo `FRC.ovpn`. O trecho deve se parecer com esse:

    # SSL/TLS parms.
    # . . .
    #ca ca.crt
    #cert client.crt
    #key client.key

Para mesclar os arquivos individuais em um perfil unificado, o conteúdo dos `ca.crt`, `client1.crt` e `client1.key` são coladas diretamente no perfil `.ovpn` usando uma sintaxe XML-like básica. O XML no final do arquivo deve ter a seguinte forma:

    <ca>
    (inserir ca.crt aqui)
    </ ca>
    <cert>
    (inserir client1.crt aqui)
    </ cert>
    <key>
    (inserir client1.key aqui)
    </ key>

AO terminar, o fim do arquivo deve ser semelhante a este exemplo:

    <ca>
    -----BEGIN CERTIFICATE-----
    . . .
    -----END CERTIFICATE-----
    </ca>

    <cert>
    Certificate:
    . . .
    -----END CERTIFICATE-----
    . . .
    -----END CERTIFICATE-----
    </cert>

    <key>
    -----BEGIN PRIVATE KEY-----
    . . .
    -----END PRIVATE KEY-----
    </key>

O arquivo `client1.crt` tem alguma informação extras nele mas não há problema em incluir o arquivo inteiro.

Salve as alterações e saia. Temos agora um perfil de cliente unificado OpenVPN para configurar o nosso `client1`.