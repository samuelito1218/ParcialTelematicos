Vagrant.configure("2") do |config|

  # ─── VM1: DNS MAESTRO ───────────────────────────────────────
  config.vm.define "maestro" do |maestro|
    maestro.vm.box = "ubuntu/focal64"
    maestro.vm.hostname = "maestro.empresa.local"
    maestro.vm.network "private_network", ip: "192.168.56.10"

    maestro.vm.provider "virtualbox" do |vb|
      vb.name   = "DNS-Maestro"
      vb.memory = "1024"
      vb.cpus   = 1
    end

    maestro.vm.provision "shell", inline: <<-SHELL
      apt-get update -y
      apt-get install -y bind9 bind9utils bind9-doc dnsutils
      echo "Maestro listo"
    SHELL
  end

  # ─── VM2: DNS ESCLAVO ───────────────────────────────────────
  config.vm.define "esclavo" do |esclavo|
    esclavo.vm.box = "ubuntu/focal64"
    esclavo.vm.hostname = "esclavo.empresa.local"
    esclavo.vm.network "private_network", ip: "192.168.56.20"

    esclavo.vm.provider "virtualbox" do |vb|
      vb.name   = "DNS-Esclavo"
      vb.memory = "1024"
      vb.cpus   = 1
    end

    esclavo.vm.provision "shell", inline: <<-SHELL
      apt-get update -y
      apt-get install -y bind9 bind9utils bind9-doc dnsutils
      echo "Esclavo listo"
    SHELL
  end

end