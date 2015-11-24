### Encaminhamento de Pacotes

Aqui configuramos o servidor para encaminhar os pacotes recebidos para a internet, caso o contrário os pacotes ficariam apenas no próprio servidor. Para habilitar o encaminhamento de pacotes é necessário editar o arquivo /etc/sysctl.conf:

    vim /etc/sysctl.conf

No começo do arquivo, procure pelas linhas:

    # Uncomment the next line to enable packet forwarding for IPv4
    #net.ipv4.ip_forward=1

Descomente a última linha para

    net.ipv4.ip_forward=1

Salve o arquivo. As alterações funcionarão no próximo boot do sistema. Para habilitar o encaminhamento sem precisar reiniciar o sistema, execute o seguinte comando:

    echo 1 > /proc/sys/net/ipv4/ip_forward

