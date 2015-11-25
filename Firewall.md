Para a execução deste passo, será utilizado o utilitário ufw, que é um _front-end_ para o _iptables_.

O primeiro passo é habilitar o tráfego SSH:

    ufw allow ssh

Agora é necessário liberar o tráfego TCP na porta 443, que é onde o OpenVPN vai funcionar:

    ufw allow 443/tcp

É necessário também habilitar a política de encaminhamento do ufw. Para fazer isso editamos o arquivo `/etc/default/ufw`:

    vim /etc/default/ufw

Procure pela linha contendo `DEFAULT_FORWARD_POLICY="DROP"` e altere `DROP` para `ACCEPT`:

    DEFAULT_FORWARD_POLICY="ACCEPT"

Agora é necessário adicionar algumas regras para a tradução de endereços e mascaramento dos clientes, para isso, é necessário editar o arquivo `/etc/ufw/before.rules`:

    vim /etc/ufw/before.rules

Adicione as seguintes linhas no início deste arquivo:

    *nat
    :POSTROUTING ACCEPT [0:0] 
    -A POSTROUTING -s 10.8.0.0/8 -o eth0 -j MASQUERADE
    COMMIT

Uma vez feitas as edições, podemos enfim habilitar o ufw:

    ufw enable

Se por acaso você receber a seguinte mensagem:

    Command may disrupt existing ssh connections. Proceed with operation (y|n)?

Responda `y`, você então deverá receber a seguintes resposta:

    Firewall is active and enabled on system startup

Para verificar as regras do ufw a qualquer momento, utilize:

    ufw status

