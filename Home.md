# Get conda 
`wget https://repo.anaconda.com/archive/Anaconda2-2018.12-Linux-x86_64.sh `
# Install conda
`bash Anaconda2-2018.12-Linux-x86_64.sh `
# Copy the location of its source at the end of install it should look like this:

`source /home/alex/anaconda2/etc/profile.d/conda.sh`

# Activate conda 
`conda activate`

# Install these 
`sudo apt install git`
`sudo apt-get install build-essential`

# Get pyptv
`git clone --recursive http://github.com/alexlib/pyptv.git pyptv`

# cd into the directory 
`cd pyptv`

#build env
`conda create -n pyptv python=2.7 numpy=1.10 cython scikit-image chaco enable kiwisolver nose future`

# Activate
`conda activate pyptv`

# get openptv
`git clone https://github.com/OpenPTV/openptv.git`

# cd into py_bind
`cd openptv/py_bind`


# build and install 
`python setup.py prepare`
`python setup.py build`
`python setup.py install`

# Run test to see if installed correctly 
`cd test`
`nosetests`

# go back to main directory 
`cd `
# Get test folder 
`git clone https://github.com/openptv/test_cavity`

# Run program
`cd pyptv/pyptv`
`python pyptv_gui.py ../../test_cavity`

