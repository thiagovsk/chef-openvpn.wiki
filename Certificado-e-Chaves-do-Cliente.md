Até este ponto foi configurado o servidor OpenVPN, uma Autoridade de Certificação (CA) além do próprio certificado e chave do servidor. Nesta etapa usamos a CA do servidor para gerar certificados e chaves para cada dispositivo cliente que utilizará a conexão com a VPN. Esses arquivos serão posteriormente instalado nos dispositivos cliente, como um laptop ou smartphone.

### Criando a chave e o certificado

É ideal que cada cliente que se conecte à VPN possuir seu próprio certificado e chave únicos. Essa estratégia é mais segura do que criar um único certificado e uma única chave para todos os clientes.

**Nota:** Por padrão, o OpenVPN não permite conexões simultâneas com o servidor de clientes usando o mesmo certificado e chave. (Veja duplicate-cn em /etc/openvpn/server.conf.)

Para criar as credenciais de autenticação separados para cada dispositivo que pretende se conectar à VPN, é necessário executar esta etapa para cada um dos dispositivos, alterando o nome `client1` para algo diferente, como `client2` ou `iphone2`. Com credenciais separadas por dispositivo, elas podem ser desativadas no servidor individualmente, caso necessário. Os exemplos seguintes deste tutorial usarão `client1` como o nome do nosso dispositivo de cliente.

Assim como fizemos com a chave do servidor, agora vamos construir uma chave para nosso cliente `client1`. Você deve ainda estar trabalhando fora de `/etc/ openvpn/easy-RSA`.

`./build-key client1`

Mais uma vez você será solicitado para alterar ou confirmar as variáveis ​​Nome Exclusivo nos dois _prompts_ que devem ser deixados em branco. Pressione a tecla `ENTER` para aceitar os padrões.

    Please enter the following 'extra' attributes
    to be sent with your certificate request
    A challenge password []:
    An optional company name []:

Assim como antes, responda as duas perguntas com (y):

    Sign the certificate? [y/n]
    1 out of 1 certificate requests certified, commit? [y/n]

Se a compilação chave foi bem-sucedida, a saída será novamente:

    Write out database with 1 new entries
    Data Base Updated

O arquivo de configuração do cliente também devem ser copiados para o diretório do Easy-RSA. Vamos usá-lo como um modelo que poderá ser baixado para dispositivos cliente para que possam ser editados. No processo de cópia, a extensão do arquivo de configuração `.conf` deve ser alterada para `.ovpn` porque a extensão do arquivo .ovpn é o que os clientes VPN utilizam.

    cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf /etc/openvpn/easy-rsa/keys/client.ovpn

Você pode repetir esta seção novamente para cada cliente, substituindo `client1` com o nome do cliente apropriado.

### Transferência de certificados e chaves para Dispositivos Cliente

Lembre-se dos passos anteriores que criamos os certificados de cliente e chaves, e que eles são armazenados no servidor OpenVPN em `/etc/openvpn/easy-rsa/keys`.

Para cada cliente é preciso transferir os arquivos de certificado de cliente, sua chave e o modelo para uma pasta no nosso computador local ou em outro dispositivo cliente.

Neste exemplo, o nosso dispositivo `client1` requer seu certificado e a chave, localizado no servidor em:

    /etc/openvpn/easy-rsa/keys/client1.crt
    /etc/openvpn/easy-rsa/keys/client1.key

Os arquivos `ca.crt` e `client.ovpn` são os mesmos para todos os clientes. Baixe esses dois arquivos; note que o arquivo `ca.crt` está em um diretório diferente do que os outros:

    /etc/openvpn/easy-rsa/keys/client.ovpn
    /etc/openvpn/ca.crt


A aplicação para realizar a transferência destes arquivos vai depender de sua escolha e do sistema operacional do dispositivo, mas é recomendado que a aplicação suporte SFTP (protocolo de transferência de arquivos SSH) ou SCP (Secure Copy) como _backend_. Isto irá transportar arquivos de autenticação VPN do seu cliente através de uma conexão criptografada.

Aqui está um exemplo de comando SCP usando o nosso cliente `client1`. Ele coloca o `client1.key` arquivo no diretório de _Downloads_ no computador local.

    scp root@<endereço-ip-servidor>:/etc/openvpn/easy-rsa/keys/client1.key ~/Downloads

Ao final, verifique se você tem esses quatro arquivos em seu dispositivo cliente:

    client1.crt
    client1.key
    client.ovpn
    ca.crt
