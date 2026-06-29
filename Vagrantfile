Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.define "frontend-vm" do |frontend|
    frontend.vm.hostname = "frontend-vm"
    frontend.vm.network "private_network", ip: "192.168.56.10"
    frontend.vm.provider "virtualbox" do |vb|
      vb.memory = 512
      vb.cpus = 1
    end
  end

  config.vm.define "backend-vm" do |backend|
    backend.vm.hostname = "backend-vm"
    backend.vm.network "private_network", ip: "192.168.56.11"
    backend.vm.provider "virtualbox" do |vb|
      vb.memory = 512
      vb.cpus = 1
    end
  end

  config.vm.define "db-vm" do |db|
    db.vm.hostname = "db-vm"
    db.vm.network "private_network", ip: "192.168.56.12"
    db.vm.provider "virtualbox" do |vb|
      vb.memory = 768
      vb.cpus = 1
    end
  end

end