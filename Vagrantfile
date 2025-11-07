# -*- mode: ruby -*-
# vi: set ft=ruby :
ENV['VAGRANT_SERVER_URL'] = 'https://vagrant.elab.pro'

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  N = 2
  (1..N).each do |i|
    config.vm.define "host#{i}" do |node|
    node.vm.box = "bento/ubuntu-24.04"
    node.vm.hostname = "host#{i}"
    node.vm.network "private_network", ip:"192.168.56.1#{i}"
    node.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.name = "host#{i}"
      vb.cpus = 1
    end
    node.vm.provision "shell", inline: <<-SHELL
      apt-get update; apt-get install -y mc
      SHELL
    end
  end
end

