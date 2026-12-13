# Práctica DNS con BIND - red 192.168.57.0/24
Vagrant.configure("2") do |config|
  # Sistema base de todas las máquinas
  config.vm.box = "debian/bookworm64"

   # Servidor DNS primario
  config.vm.define "ns1" do |ns1|
    ns1.vm.hostname = "ns1.javier.test"
    ns1.vm.network "private_network", ip: "192.168.57.10"
    # Instalación de BIND y herramientas de consulta (dig, nslookup)
    ns1.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y bind9 bind9utils dnsutils
    SHELL
    # Copia la configuración de BIND, la comprueba y reinicia el servicio
    ns1.vm.provision "file", source: "config/named.conf.options", destination: "/tmp/named.conf.options"
    ns1.vm.provision "shell", inline: <<-SHELL
      cp /tmp/named.conf.options /etc/bind/
      named-checkconf && systemctl restart named
    SHELL
        # Zonas directa e inversa del servidor primario
    ns1.vm.provision "file", source: "config/named.conf.local.ns1", destination: "/tmp/named.conf.local"
    ns1.vm.provision "file", source: "config/db.javier.test", destination: "/tmp/db.javier.test"
    ns1.vm.provision "file", source: "config/db.192.168.57", destination: "/tmp/db.192.168.57"
    ns1.vm.provision "shell", inline: <<-SHELL
      cp /tmp/named.conf.local /tmp/db.javier.test /tmp/db.192.168.57 /etc/bind/
      named-checkconf && systemctl restart named
    SHELL
  end

      # Servidor DNS secundario
  config.vm.define "ns2" do |ns2|
    ns2.vm.hostname = "ns2.javier.test"
    ns2.vm.network "private_network", ip: "192.168.57.11"
    # Instalación de BIND y herramientas de consulta (dig, nslookup)
    ns2.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y bind9 bind9utils dnsutils
    SHELL
    # Copia la configuración de BIND, la comprueba y reinicia el servicio
    ns2.vm.provision "file", source: "config/named.conf.options", destination: "/tmp/named.conf.options"
    ns2.vm.provision "shell", inline: <<-SHELL
      cp /tmp/named.conf.options /etc/bind/
      named-checkconf && systemctl restart named
    SHELL
        # Declaración de las zonas como secundario
    ns2.vm.provision "file", source: "config/named.conf.local.ns2", destination: "/tmp/named.conf.local"
    ns2.vm.provision "shell", inline: <<-SHELL
      cp /tmp/named.conf.local /etc/bind/
      named-checkconf && systemctl restart named
    SHELL
  end

  # Cliente: para probar que no puede hacer transferencias de zona
  config.vm.define "cliente" do |cliente|
    cliente.vm.hostname = "cliente.javier.test"
    cliente.vm.network "private_network", ip: "192.168.57.20"
    cliente.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y dnsutils
    SHELL
  end
end