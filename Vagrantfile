Vagrant.configure("2") do |config|
  config.vm.define "nginx_reverse_proxy" do |nginx|
    nginx.vm.box = "net9/ubuntu-24.04-arm64"
    nginx.vm.hostname = "nginx-reverse-proxy"
    nginx.vm.network "public_network", bridge: "en0: Wi-Fi"
    nginx.vm.provider "virtualbox" do |vb|
      vb.name = "nginx reverse proxy"
      vb.memory = 1024
      vb.cpus = 1
    end
    nginx.vm.network "forwarded_port", guest: 80, host: 80
    nginx.vm.network "forwarded_port", guest: 443, host: 443
    nginx.vm.synced_folder ".", "/home/vagrant/host"
  end

  config.vm.define "node_back" do |node|
    node.vm.box = "net9/ubuntu-24.04-arm64"
    node.vm.hostname = "node-back"
    node.vm.provider "virtualbox" do |vb|
      vb.name = "node back"
      vb.memory = 2048
      vb.cpus = 2
    end
    node.vm.network "public_network", bridge: "en0: Wi-Fi"
    node.vm.synced_folder ".", "/home/vagrant/host"
    node.vm.provision "shell", inline: <<-SHELL
      sudo apt update -y
      sudo apt install -y nodejs npm
    SHELL
  end

  config.vm.define "py_back" do |py|
    py.vm.box = "net9/ubuntu-24.04-arm64"
    py.vm.hostname = "py-back"
    py.vm.provider "virtualbox" do |vb|
      vb.name = "py back"
      vb.memory = 1024
      vb.cpus = 1
    end
    py.vm.network "public_network", bridge: "en0: Wi-Fi"
    py.vm.synced_folder ".", "/home/vagrant/host"
    py.vm.provision "shell", inline: <<-SHELL
      sudo apt update -y
      sudo apt install -y python3 python3.12-venv python3-pip
    SHELL
  end
end
