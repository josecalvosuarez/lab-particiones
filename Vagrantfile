# -*- mode: ruby -*-
# vi: set ft=ruby :

# Lab: Gestión de Particiones en Linux
#
# Discos creados:
#   /dev/sda  — disco raíz del sistema (gestionado por Vagrant/VirtualBox)
#   /dev/sdb  — disco de práctica 1 (10 GB, sin particionar)
#   /dev/sdc  — disco de práctica 2 (10 GB, sin particionar)
#
# Requisitos: VirtualBox 7.0+ y Vagrant 2.3+
# Apple Silicon (M1/M2/M3): ver sección "Solución de problemas" en README.md

BASE_DIR = File.dirname(File.expand_path(__FILE__))

Vagrant.configure("2") do |config|
  config.vm.box      = "bento/ubuntu-22.04"
  config.vm.hostname = "lab-particiones"

  # Reenvío de puerto SSH estándar ya lo gestiona Vagrant; añadimos acceso
  # opcional al sistema por si el instructor quiere exponer servicios.
  # config.vm.network "forwarded_port", guest: 80, host: 8080

  config.vm.provider "virtualbox" do |vb|
    vb.name   = "lab-particiones"
    vb.memory = 2048
    vb.cpus   = 2
    vb.gui    = false

    # ── Disco B (/dev/sdb) ────────────────────────────────────────────────
    disco_b = File.join(BASE_DIR, '.vagrant', 'disco_b.vdi')
    unless File.exist?(disco_b)
      vb.customize ['createmedium', 'disk',
                    '--filename', disco_b,
                    '--size',     10_240,
                    '--format',   'VDI']
    end
    vb.customize ['storageattach', :id,
                  '--storagectl', 'SATA Controller',
                  '--port',    1,
                  '--device',  0,
                  '--type',    'hdd',
                  '--medium',  disco_b]

    # ── Disco C (/dev/sdc) ────────────────────────────────────────────────
    disco_c = File.join(BASE_DIR, '.vagrant', 'disco_c.vdi')
    unless File.exist?(disco_c)
      vb.customize ['createmedium', 'disk',
                    '--filename', disco_c,
                    '--size',     10_240,
                    '--format',   'VDI']
    end
    vb.customize ['storageattach', :id,
                  '--storagectl', 'SATA Controller',
                  '--port',    2,
                  '--device',  0,
                  '--type',    'hdd',
                  '--medium',  disco_c]
  end

  # ── Aprovisionamiento inicial ─────────────────────────────────────────────
  config.vm.provision "shell", inline: <<-SHELL
    export DEBIAN_FRONTEND=noninteractive
    apt-get update -qq
    apt-get install -y -qq parted gdisk xfsprogs util-linux

    echo ""
    echo "╔══════════════════════════════════════════════════╗"
    echo "║       Entorno del laboratorio listo              ║"
    echo "╚══════════════════════════════════════════════════╝"
    echo ""
    echo "Dispositivos de bloque disponibles:"
    lsblk
  SHELL
end
