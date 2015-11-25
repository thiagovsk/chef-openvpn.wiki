Para este tutorial será utilizada a distribuição GNU/Linux Debian 8.2 x64.

### Atualizando o Sistema

Antes de instalar qualquer pacote, o primeiro passo é atualizar o sistema:

    $ apt-get update
    $ apt-get upgrade


### Instalando o OpenVPN
Com o sistema devidamente atualizado, instale o servidor OpenVPN e o utilitário EasyRSA:

    $ apt-get install openvpn easy-rsa

### Configuração
Ao instalar o servidor OpenVPN o mesmo virá com um arquivo de configuração de exemplo, o qual precisamos copiar para /etc/openvpn. Isso é feito com o seguinte comando:

    $ gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz > /etc/openvpn/server.conf

Uma vez extraído o arquivo de configuração, abra-o com seu editor de texto favorito. Neste exemplo será utilizado o editor VIM:

    $ vim /etc/openvpn/server.conf

É necessário realizar várias edições neste arquivo. Procure pela seção parecida com essas linhas:
    # Diffie hellman parameters.
    # Generate your own with:
    # openssl dhparam -out dh1024.pem 1024
    # Substitute 2048 for 1024 if you are using
    # 2048 bit keys.
    dh dh1024.pem

Edite a linha contendo dh dh1024.pem para:

    dh2048.pem

Para utilizar chaves RSA com 2048 bits.

Ainda neste arquivo, procure pela seção:

```
   # If enabled, this directive will configure
   # all clients to redirect their default
   # network gateway through the VPN, causing
   # all IP traffic such as web browsing and
   # and DNS lookups to go through the VPN
   # (The OpenVPN server machine may need to NAT
   # or bridge the TUN/TAP interface to the internet
   # in order for this to work properly).
   ;push "redirect-gateway def1 bypass-dhcp"
```

Descomente a linha

    ;push "redirect-gateway def1 bypass-dhcp"

para

    push "redirect-gateway def1 bypass-dhcp"

Isso fará com que o servidor redirecione o tráfego do cliente todo pelo VPN.

A próxima alteração a ser realizada é nessa parte do arquivo:

```
    # Certain Windows-specific network settings
    # can be pushed to clients, such as DNS
    # or WINS server addresses.  CAVEAT:
    # http://openvpn.net/faq.html#dhcpcaveats
    # The addresses below refer to the public
    # DNS servers provided by opendns.com.
    ;push "dhcp-option DNS 208.67.222.222"
    ;push "dhcp-option DNS 208.67.220.220"
```

Descomente as últimas duas linhas dessa parte para

    push "dhcp-option DNS 208.67.222.222"
    push "dhcp-option DNS 208.67.220.220"

Para registrar o servidor DNS que será utilizado para resolver nomes. Essa configuração é feita com o
intuito de fazer com que todo o tráfego DNS seja feito pelo VPN, sempre que possível.

A última edição a ser feita neste arquivo é na parte:

```
    # You can uncomment this out on
    # non-Windows systems.
    ;user nobody
    ;group nogroup
```

Descomente as últimas duas linhas dessa parte para ficar:

```
    user nobody
    group nogroup
```

Por padrão o OpenVNP vai ser executado como usuário **root** e portanto com total acesso ao sistema. Com essas linhas configura-se o OpenVPN a utilizar o usuário **nobody** no grupo **nogroup**, que são o usuário e grupo utilizados para executar aplicações não confiáveis.

Salve o arquivo e feche seu editor.
