# vm-formativa
Requisitos
  Hardware por máquina virtual
  RAM: 8 GB
  Disco: 30 GB
  CPU: 2 vCPU
  Software necesario
  VirtualBox o VMware
Imagen ISO de:
  Windows Server 2019
  Linux (Rocky Linux / AlmaLinux / RHEL 9)
1. Máquina Virtual Windows Server 2019
  1.1 Crear la máquina virtual
  Abrir VirtualBox o VMware
  Crear una nueva máquina virtual:
  Nombre: WindowsServer2019
  Tipo: Windows
  Versión: Windows Server 2019
  Asignar recursos:
  RAM: 8 GB
  CPU: 2
  Disco: 30 GB (dinámico)
1.2 Instalación del sistema
  Montar la imagen ISO de Windows Server 2019
  Iniciar la máquina virtual
  Seleccionar:
  Windows Server 2019 Standard (Desktop Experience)
  Completar la instalación:
  Idioma
  Configación inicial
  Contraseña de administrador
1.3 Configuración de red e IP
  Ir a:
    Panel de Control → Centro de redes → Cambiar configuración del adaptador
    Configurar IP (automática o manual)
   Verificar con:
     ipconfig
1.4 Habilitar acceso remoto (RDP)
  Ir a:
    Server Manager → Local Server
    Activar Remote Desktop
    Permitir RDP en el Firewall
  Probar conexión desde otra máquina:
    mstsc
2. Máquina Virtual Linux (RHEL 9 o similar)
  2.1 Crear la máquina virtual
  Crear una nueva máquina virtual:
  Nombre: LinuxServer
  Tipo: Linux
  Versión: Red Hat (64-bit)
  Asignar:
  RAM: 8 GB
  CPU: 2
  Disco: 30 GB
2.2 Instalación del sistema
  Montar la imagen ISO de Linux
  Iniciar la máquina virtual
  Elegir instalación mínima (CLI)
  Configurar:
  Usuario
  Contraseña root
  Zona horaria
2.3 Verificar dirección IP
  Ejecutar:
    ip a
2.4 Habilitar acceso remoto (SSH)
  Instalar servicio SSH:
    sudo dnf install openssh-server -y
  Iniciar y habilitar el servicio:
  sudo systemctl start sshd
  sudo systemctl enable sshd

Verificar estado:
  sudo systemctl status sshd
2.5 Configurar Firewall
  sudo firewall-cmd --permanent --add-service=ssh
  sudo firewall-cmd --reload
