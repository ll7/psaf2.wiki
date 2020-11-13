Auf Ubuntu 20.04:
sudo apt-get update 
sudp apt-get upgrade

Lade von https://github.com/carla-simulator/carla/releases/tag/0.9.10 "CARLA_0.9.10.tar.gz
Im Verzeichnis:
/ImportAssets.sh

/CarlaUE4.sh
Um Carla zu starten.

Installiere Python 3.7.9 (z.B. mit pyenv)
in carla/PythonApi/carla/dist:
easy_insteasy_install carla-0.9.10-py3.7-linux-x86_64.egg 
pip install numpy
pip install pygame
in carla/PythonApi/Examples:
python3 spawn_npc.py

Fertig!