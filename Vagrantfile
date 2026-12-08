# -*- mode: ruby -*-
# vi: set ft=ruby :

# Workaround: on macOS 27.2.1, Socket.tcp(..., connect_timeout:) wrongly reports
# closed ports as open, which makes Vagrant see false port collisions.
# See docs/troubleshooting.md.
require "socket"
module Vagrant
  module Util
    module IsPortOpen
      def is_port_open?(host, port)
        TCPSocket.new(host, port).close
        true
      rescue Errno::ETIMEDOUT, Errno::ECONNREFUSED, Errno::EHOSTUNREACH,
             Errno::ENETUNREACH, Errno::EACCES, Errno::ENOTCONN, Errno::EALREADY
        false
      end
    end
  end
end


Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_version = "202510.26.0"
  config.vm.hostname = "platform"

  config.vm.provider "virtualbox" do |vb|
    vb.cpus = 4
    vb.memory = 6144
  end

  config.vm.network "forwarded_port", guest: 80,   host: 18080, host_ip: "127.0.0.1", auto_correct: true
  config.vm.network "forwarded_port", guest: 8081, host: 18081, host_ip: "127.0.0.1", auto_correct: true

  config.vm.synced_folder ".", "/vagrant", SharedFoldersEnableSymlinksCreate: false

  config.vm.provision "base", type: "shell", path: "scripts/01-base.sh"
  #config.vm.provision "docker", type: "shell", path: "scripts/02-docker.sh"
  #config.vm.provision "k3s", type: "shell", path: "scripts/03-k3s.sh"
  #config.vm.provision "registry", type: "shell", path: "scripts/04-registry.sh"
  #config.vm.provision "jenkins", type: "shell", path: "scripts/05-jenkins.sh"
end
