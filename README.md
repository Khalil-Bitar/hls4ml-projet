**#activate env**
source notebook/.venv/bin/activate



**#jupyter**
jupyter notebook --no-browser



###### **Pour installer qkerasv3**



(venv\_hls4ml) pip install git+https://github.com/fastmachinelearning/qkerasV3.git



###### **remplace :**



hls\_model = hls4ml.converters.convert\_from\_keras\_model(
&#x20;   model,
&#x20;   hls\_config=config,
&#x20;   backend='Vitis',
&#x20;   output\_dir='/mnt/d/hls4ml\_prjs/hls4ml\_prj\_qkeras\_part2',
&#x20;   part='xc7a100tcsg324-1',
)



hls\_model.build()





###### **VITIS :**



cd /d D:\\hls4ml\_prjs\\**XXXXX**
vitis-run --mode hls --tcl build\_prj.tcl

