## dicas gerais
baseado no script  https://gist.github.com/amstanley/9da7febc9a3e3c2228ee

---------------
alguns problemas encontrados

https://github.com/tesseract-ocr/tesseract/issues/777

apt-get install autoconf-archive

sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev

apt-get install libcurl4-openssl-dev

--------------

wget http://ftp.us.debian.org/debian/pool/main/l/log4cplus/liblog4cplus-1.0-4_1.0.4-1.2_armhf.deb

dpkg -i liblog4cplus-1.0-4_1.0.4-1.2_armhf.deb

-----------------

checking for LEPTONICA... no

configure: error: Leptonica 1.74 or higher is required. Try to install libleptonica-dev package.
root@raspberrypi:/home/pi/openalpr/libraries/tesseract# apt-get install libleptonica-dev

--------------------------------
## versoes compativeis entre si

baixar e compilar  leptonica 1.74.1

tesseract 3.05.0 (nao usar ultima versao)
opencv 3.4
opencv contrib na mesma versao do opencv

tesseract -v 

tesseract 3.05.00dev
 leptonica-1.74.1
  libgif 5.1.4 : libjpeg 6b (libjpeg-turbo 1.5.1) : libpng 1.6.28 : libtiff 4.0.8 : zlib 1.2.8 : libwebp 0.5.2 : libopenjp2 2.1.2
 
tesseract 3.05-dev funciona com leptonica 1.75

a partir desta versao diz changelog que funciona com cmake

-------------------------

### erro compilar opencv devido ao gcc ser mais moderno que o a aplicacao

```-D ENABLE_PRECOMPILED_HEADERS=OFF.```
--------------------------------
```-DWITH_FFMPEG=OFF para remover compilacao com ffmpeg / erro perto de 27%```


-----------------------------------------------
usando openalpr com video streaming (apenas mjpeg funciona)

criar arquivos de conf /etc/openalpr/alprd.conf e openalpr...  

usar stream mjpg com formato http://user:pass@ip:port/cgi-bin/video.cgi?msubmenu=mjpg
url samsung 6011

-----------------------------------------







