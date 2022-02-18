# How to run realsense_stream on the machine that has realsense connected for now
Currently, it is working with local corelink server. If we want to use remote one, plz allow me more time to debug on it.

## Start local corelink server
1. open a cmd line and `cd C:\Users\FRL\Documents\GitHub\corelink\server`
2. `node corelink.js`
## run realsense script
1. open an anaconda cmd and `conda activate realsense`
2. `cd C:\Users\FRL\Documents\GitHub\immersive-presentation`
3. `python realsense_bytestream.py`
4. Now you will see an opencv window showing realsense depth and color image
## start metaroom browser client
1. open another anaconda cmd
2. `cd C:\Users\FRL\Documents\GitHub\immersive-presentation`
3. `python run.py`
4. open browser and go to HTTP://localhost:8000/sig21.html/
5. press button `realsense`