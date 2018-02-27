Welcome to the openalpr wiki!
https://github.com/tesseract-ocr/tesseract/issues/777
apt-get install autoconf-archive

sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev

apt-get install libcurl4-openssl-dev



wget http://ftp.us.debian.org/debian/pool/main/l/log4cplus/liblog4cplus-1.0-4_1.0.4-1.2_armhf.deb

dpkg -i liblog4cplus-1.0-4_1.0.4-1.2_armhf.deb

checking for LEPTONICA... no
configure: error: Leptonica 1.74 or higher is required. Try to install libleptonica-dev package.
root@raspberrypi:/home/pi/openalpr/libraries/tesseract# apt-get install libleptonica-dev


baixar e compilar  leptonica 1.75
baixar opencv contrib 3.41
opencv 3.4



versao 
tesseract 3.05-dev funciona com leptonica 1.75

a partir desta versao diz changelog que funciona com cmake


erro compilar opencv devido ao gcc ser mais moderno que o a aplicacao

ENABLE_PRECOMPILED_HEADERS=OFF.

-DWITH_FFMPEG=OFF para remover compilacao com ffmpeg / erro perto de 27%










