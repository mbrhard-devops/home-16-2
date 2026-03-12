# Домашнее задание к занятию 16.2 "`Применение принципов IaaC в работе с виртуальными машинами`" - `Маховский Виктор`


## Задача 1
Установите на личный Linux-компьютер или учебную **локальную** ВМ с Linux следующие сервисы(желательно ОС ubuntu 20.04):

- [VirtualBox](https://www.virtualbox.org/),
- [Vagrant](https://github.com/netology-code/devops-materials), рекомендуем версию 2.3.4
- [Packer](https://github.com/netology-code/devops-materials/blob/master/README.md) версии 1.9.х + плагин от Яндекс Облако по [инструкции](https://cloud.yandex.ru/docs/tutorials/infrastructure-management/packer-quickstart)
- [уandex cloud cli](https://cloud.yandex.com/ru/docs/cli/quickstart) Так же инициализируйте профиль с помощью ```yc init``` .


Примечание: Облачная ВМ с Linux в данной задаче не подойдёт из-за ограничений облачного провайдера. У вас просто не установится virtualbox.

### Ответ:

`Код:`
```
apt install virtualbox

wget https://hashicorp-releases.yandexcloud.net/vagrant/2.4.9/vagrant_2.4.9-1_amd64.deb

dpkg -i vagrant_2.4.9-1_amd64.deb

wget https://hashicorp-releases.yandexcloud.net/packer/1.15.0/packer_1.15.0_linux_amd64.zip

apt install unzip
unzip packer_1.15.0_linux_amd64.zip -d ~
cp packer /usr/local/bin/

nano config.pkr.hcl

packer init config.pkr.hcl

curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash

yc init

yc config list

```

![IaaC-task 1-1](img/HW-16-2-1-1.png)

![IaaC-task 1-2](img/HW-16-2-1-2.png)

![IaaC-task 1-3](img/HW-16-3-1-3.png)

---


## Задача 2

1. Убедитесь, что у вас есть ssh ключ в ОС или создайте его с помощью команды ```ssh-keygen -t ed25519```
2. Создайте виртуальную машину Virtualbox с помощью Vagrant и  [Vagrantfile](https://github.com/netology-code/virtd-homeworks/blob/shvirtd-1/05-virt-02-iaac/src/Vagrantfile) в директории src.
3. Зайдите внутрь ВМ и убедитесь, что Docker установлен с помощью команды:
```
docker version && docker compose version
```

3. Если Vagrant выдаёт ошибку (блокировка трафика):
```
URL: ["https://vagrantcloud.com/bento/ubuntu-20.04"]     
Error: The requested URL returned error: 404:
```

Выполните следующие действия:

- Используйте [зеркало](https://vagrant.elab.pro/downloads/) файл-образ "bento/ubuntu-24.04".

**Важно:**    
- Если ваша хостовая рабочая станция - это windows ОС, то у вас могут возникнуть проблемы со вложенной виртуализацией. Ознакомиться со cпособами решения можно [по ссылке](https://www.comss.ru/page.php?id=7726).

- Если вы устанавливали hyper-v или docker desktop, то  все равно может возникать ошибка:  
`Stderr: VBoxManage: error: AMD-V VT-X is not available (VERR_SVM_NO_SVM)`   
 Попробуйте в этом случае выполнить в Windows от администратора команду `bcdedit /set hypervisorlaunchtype off` и перезагрузиться.

- Если ваша рабочая станция в меру различных факторов не может запустить вложенную виртуализацию - допускается неполное выполнение(до ошибки запуска ВМ)

### Ответ:

Из РФ действительно не заработало, так что мой файл выглядит так:

![IaaC-task 2-1](img/HW-16-2-2-1.png)

`Код:`
```
nano Vagrantfile 

vagrant box add bento/ubuntu-24.04

vagrant box list
```

![IaaC-task 2-2](img/HW-16-2-2-2.png)


Изначально на windows server 2019 поднята служба hyper-v и уже на ней крутится моя тестовая машина Ubuntu-24.04. И для разрешения виртуализации на виртуальных машинах hyper-v нужно воспользоваться командой: 

`Код:`
```
# Может кому будет полезно
Set-VMProcessor -VMName "ИмяВашейВМ" -ExposeVirtualizationExtensions $true

vagrant up

vagrant status

vagrant ssh

cat /etc/*release

docker version && docker compose version

vagrant destroy
```

![IaaC-task 2-3](img/HW-16-2-2-3.png)

![IaaC-task 2-4](img/HW-16-2-2-4.png)

![IaaC-task 2-5](img/HW-16-2-2-5.png)

![IaaC-task 2-6](img/HW-16-2-2-6.png)

![IaaC-task 2-7](img/HW-16-2-2-7.png)

---


## Задача 3

1. Отредактируйте файл    [mydebian.json.pkr.hcl](https://github.com/netology-code/virtd-homeworks/blob/shvirtd-1/05-virt-02-iaac/src/mydebian.json.pkr.hcl)  или [mydebian.jsonl](https://github.com/netology-code/virtd-homeworks/blob/shvirtd-1/05-virt-02-iaac/src/mydebian.json) в директории src (packer умеет и в json, и в hcl форматы):
   - добавьте в скрипт установку docker. Возьмите скрипт установки для debian из  [документации](https://docs.docker.com/engine/install/debian/)  к docker, 
   - дополнительно установите в данном образе htop и tmux.(не забудьте про ключ автоматического подтверждения установки для apt)
3. Найдите свой образ в web консоли yandex_cloud
4. Необязательное задание(*): найдите в документации yandex cloud как найти свой образ с помощью утилиты командной строки "yc cli".
5. Создайте новую ВМ (минимальные параметры) в облаке, используя данный образ.
6. Подключитесь по ssh и убедитесь в наличии установленного docker.
7. Удалите ВМ и образ.
8. **ВНИМАНИЕ!** Никогда не выкладываете oauth token от облака в git-репозиторий! Утечка секретного токена может привести к финансовым потерям. После выполнения задания обязательно удалите секретные данные из файла mydebian.json и mydebian.json.pkr.hcl. (замените содержимое токена на  "ххххх")
9. В качестве ответа на задание  загрузите результирующий файл в ваш ЛК.

### Ответ:

Отлично провел два часа времени, но по итогу:

`Код:`
```
nano mydebian.pkr.hcl

yc vpc network create --name net --labels my-label=home-net --description "My network"
yc vpc subnet create --name subnet --folder-id $(cat folderid) --zone ru-central1-b --range 10.0.1.0/24 --network-name net

yc vpc subnet list --folder-id $FOLDER_ID

packer validate mydebian.pkr.hcl

packer build mydebian.pkr.hcl

yc compute image list --folder-id $FOLDER_ID
```

![IaaC-task 3-1](img/HW-16-2-3-1.png)

![IaaC-task 3-2](img/HW-16-2-3-2.png)

---

