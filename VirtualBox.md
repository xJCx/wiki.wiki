# Как использовать реальный диск или раздел в виртуалке

Запускать все с правами администратора

> VBoxManage internalcommands listpartitions -rawdisk \\.\PhysicalDrive0

> VBoxManage internalcommands createrawvmdk -filename "D:\Partintion3.vmdk" -rawdisk \\.\PhysicalDrive0 -partitions 3

Common Errors
VERR_ACCESS_DENIED
If you get the “VERR_ACCESS_DENIED”, make sure you have started the “Command Prompt” with administrator privileges, see first step in “Create Virtual Drive using VBoxManage”.
Запустить Vbox с правами администратора

https://hameedullah.com/how-to-use-windows-drive-as-a-hard-disk-on-virtualbox-vm.html