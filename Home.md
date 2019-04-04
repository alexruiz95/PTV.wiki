
`wget https://repo.anaconda.com/archive/Anaconda2-2018.12-Linux-x86_64.sh `

bash Anaconda2-2018.12-Linux-x86_64.sh 

source /home/alex/anaconda2/etc/profile.d/conda.sh

conda activate

sudo apt install git
sudo apt-get install build-essential

git clone --recursive http://github.com/alexlib/pyptv.git pyptv

cd pyptv/

conda activate pyptv

git clone https://github.com/OpenPTV/openptv.git

cd openptv/

cd py_bind/

python setup.py prepare
python setup.py build
python setup.py install
cd test
nosetests

cd 

git clone https://github.com/openptv/test_cavity
cd pyptv/pyptv

python pyptv_gui.py ../../test_cavity

