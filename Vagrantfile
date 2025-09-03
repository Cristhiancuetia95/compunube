# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  config.vm.box = "bento/ubuntu-22.04"

  # Máquina cliente
  config.vm.define :clienteUbuntu do |clienteUbuntu|
    clienteUbuntu.vm.network :private_network, ip: "192.168.100.2"
    clienteUbuntu.vm.hostname = "clienteUbuntu"
    clienteUbuntu.vm.provider "virtualbox" do |vb|
      vb.name = "VM_Cliente_Ubuntu"
      vb.gui = true
      vb.memory = "2048"
      vb.cpus = 2
    end
  end

  # Máquina servidor con LXD y contenedores web
  config.vm.define :servidorUbuntu do |servidorUbuntu|
    servidorUbuntu.vm.network :private_network, ip: "192.168.100.3"
    servidorUbuntu.vm.hostname = "servidorUbuntu"
    servidorUbuntu.vm.provider "virtualbox" do |vb|
      vb.name = "VM_Servidor_Ubuntu"
      vb.gui = true
      vb.memory = "2048"
      vb.cpus = 2
    end

    servidorUbuntu.vm.provision "shell", inline: <<-SHELL
      apt-get update -y
      apt-get install -y lxd lxd-client
      newgrp lxd
      lxd init --auto

      # Contenedores principales
      lxc launch ubuntu:22.04 web1
      lxc launch ubuntu:22.04 web2

      # Contenedores de backup
      lxc launch ubuntu:22.04 web_backup1
      lxc launch ubuntu:22.04 web_backup2

      sleep 20

      # Apache en todos los contenedores
      for c in web1 web2 web_backup1 web_backup2; do
        lxc exec $c -- apt-get update -y
        lxc exec $c -- apt-get install -y apache2
      done

      # Index personalizado
      lxc exec web1 -- bash -c "echo '<h1>Hola desde web1</h1>' > /var/www/html/index.html"
      lxc exec web2 -- bash -c "echo '<h1>Hola desde web2</h1>' > /var/www/html/index.html"
      lxc exec web_backup1 -- bash -c "echo '<h1>Hola desde web_backup1</h1>' > /var/www/html/index.html"
      lxc exec web_backup2 -- bash -c "echo '<h1>Hola desde web_backup2</h1>' > /var/www/html/index.html"
    SHELL
  end

  # Máquina balanceador con HAProxy
  config.vm.define :balanceadorUbuntu do |balanceadorUbuntu|
    balanceadorUbuntu.vm.network :private_network, ip: "192.168.100.4"
    balanceadorUbuntu.vm.hostname = "balanceadorUbuntu"

    # Forward de puertos hacia el host
    balanceadorUbuntu.vm.network "forwarded_port", guest: 80, host: 8080, auto_correct: true
    balanceadorUbuntu.vm.network "forwarded_port", guest: 8404, host: 8404, auto_correct: true

    balanceadorUbuntu.vm.provider "virtualbox" do |vb|
      vb.name = "VM_Balanceador_Ubuntu"
      vb.gui = true
      vb.memory = "2048"
      vb.cpus = 2
    end

    balanceadorUbuntu.vm.provision "shell", inline: <<-SHELL
      apt-get update -y
      apt-get install -y lxd lxd-client haproxy
      newgrp lxd
      lxd init --auto

      # Crear contenedor HAProxy
      lxc launch ubuntu:22.04 haproxy
      sleep 10

      # Página de error personalizada
      lxc exec haproxy -- bash -c "mkdir -p /etc/haproxy/errors"
      lxc exec haproxy -- bash -c "echo 'HTTP/1.0 503 Service Unavailable\nContent-Type: text/html\n\n<h1>Servidor no disponible</h1><p>Disculpe las molestias, estamos en mantenimiento.</p>' > /etc/haproxy/errors/503.http"

      # Configuración HAProxy con servidores principales y de backup
      lxc exec haproxy -- bash -c "cat <<EOF > /etc/haproxy/haproxy.cfg
global
    log /dev/log local0
    log /dev/log local1 notice
    daemon
defaults
    log global
    mode http
    option httplog
    option dontlognull
    timeout connect 5000
    timeout client 50000
    timeout server 50000
    errorfile 503 /etc/haproxy/errors/503.http

frontend http_in
    bind *:80
    default_backend webservers

backend webservers
    balance roundrobin
    option httpchk GET /
    server web1 10.250.0.133:80 check
    server web2 10.250.0.30:80 check
    server web_backup1 10.250.0.50:80 check backup
    server web_backup2 10.250.0.51:80 check backup

listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 10s
    stats auth admin:admin
EOF"

      # Reiniciar HAProxy
      lxc exec haproxy -- systemctl enable haproxy
      lxc exec haproxy -- systemctl restart haproxy
    SHELL
  end

end
