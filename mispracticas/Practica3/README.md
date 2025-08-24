# 🌐 Práctica 3 — Docker + Flask + Consul (con Vagrant)

Guía paso a paso para ejecutar esta práctica en **dos VMs**:  
- **servidorUbuntu** (192.168.100.3)  
- **clienteUbuntu** (192.168.100.2)  

Cada sección está separada por VM. Todos los comandos están listos para copiar y pegar.

---

## 0) Requisitos en el HOST (tu PC)

1. Instalar **VirtualBox** y **Vagrant**.  
2. Crear un archivo `Vagrantfile` con el siguiente contenido:

   ```ruby
   Vagrant.configure("2") do |config|
     config.vm.box = "ubuntu/jammy64"

     config.vm.define "servidorUbuntu" do |srv|
       srv.vm.hostname = "servidorUbuntu"
       srv.vm.network "private_network", ip: "192.168.100.3"
       srv.vm.provider "virtualbox" do |vb|
         vb.memory = 2048
         vb.cpus = 2
       end
     end

     config.vm.define "clienteUbuntu" do |cli|
       cli.vm.hostname = "clienteUbuntu"
       cli.vm.network "private_network", ip: "192.168.100.2"
       cli.vm.provider "virtualbox" do |vb|
         vb.memory = 2048
         vb.cpus = 2
       end
     end
   end

