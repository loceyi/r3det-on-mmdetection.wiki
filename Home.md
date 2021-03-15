Welcome to the r3det-on-mmdetection wiki!

可以使用b站up主百度云那个文件r3det_tutorials，它里面有预置的权重文件，mmcv和mmdtection，配置环境参考：
#pytorch 1.6
#torchvision 0.7
#cudatoolkit 10.1
#mmd2.1
#mmcv 0.5.9
_libgcc_mutex             0.1                        main
addict                    2.4.0                    pypi_0    pypi
blas                      1.0                         mkl
ca-certificates           2021.1.19            h06a4308_1
certifi                   2020.12.5        py36h06a4308_0
cudatoolkit               10.1.243             h6bb024c_0
cycler                    0.10.0                   pypi_0    pypi
cython                    0.29.22                  pypi_0    pypi
freetype                  2.10.4               h5ab3b9f_0
future                    0.18.2                   pypi_0    pypi
intel-openmp              2020.2                      254
jpeg                      9b                   h024ee3a_2
kiwisolver                1.3.1                    pypi_0    pypi
lcms2                     2.11                 h396b838_0
ld_impl_linux-64          2.33.1               h53a641e_7
libedit                   3.1.20191231         h14c3975_1
libffi                    3.3                  he6710b0_2
libgcc-ng                 9.1.0                hdf63c60_0
libpng                    1.6.37               hbc83047_0
libstdcxx-ng              9.1.0                hdf63c60_0
libtiff                   4.2.0                h3942068_0
libwebp-base              1.2.0                h27cfd23_0
lz4-c                     1.9.3                h2531618_0
matplotlib                3.0.0                    pypi_0    pypi
mkl                       2020.2                      256
mkl-service               2.3.0            py36he8ac12f_0
mkl_fft                   1.3.0            py36h54f3939_0
mkl_random                1.1.1            py36h0573a6f_0
mmcv                      0.5.9                     dev_0    <develop>
mmdet                     2.1.0+unknown             dev_0    <develop>
ncurses                   6.2                  he6710b0_1
ninja                     1.10.2           py36hff7bd54_0
numpy                     1.19.2           py36h54aff64_0
numpy-base                1.19.2           py36hfa32c7d_0
olefile                   0.46                     py36_0
opencv-python             4.5.1.48                 pypi_0    pypi
openssl                   1.1.1j               h27cfd23_0
pillow                    6.2.2                    pypi_0    pypi
pip                       21.0.1           py36h06a4308_0
pycocotools               2.0.2                    pypi_0    pypi
pyparsing                 2.4.7                    pypi_0    pypi
pytest-runner             5.3.0                    pypi_0    pypi
python                    3.6.13               hdb3f193_0
python-dateutil           2.8.1                    pypi_0    pypi
pytorch                   1.6.0           py3.6_cuda10.1.243_cudnn7.6.3_0    pytorch
pyyaml                    5.4.1                    pypi_0    pypi
readline                  8.1                  h27cfd23_0
setuptools                54.1.1                   pypi_0    pypi
six                       1.15.0           py36h06a4308_0
sqlite                    3.33.0               h62c20be_0
tk                        8.6.10               hbc83047_0
torchvision               0.7.0                py36_cu101    pytorch
wheel                     0.36.2             pyhd3eb1b0_0
xz                        5.2.5                h7b6447c_0
yapf                      0.30.0                   pypi_0    pypi
zlib                      1.2.11               h7b6447c_3
zstd                      1.4.5                h9ceee32_0


mmcv和mmd可以使用百度云的，也可以从官方git上拉取编译。

需要采用dota标签格式

#开始训练

1、修改mmdet/datasets/dotav1.py中CLASSES，在/configs/r3det/datasets/dotav1_rotational_detection.py里面修改加载的数据集路径和名字，注意是./data/dota

修改/configs/r3det/models/r3det_r50_fpn.py 添加merge class nms类别

2、修改configs/r3det/models/r3det_r50_fpn.py中num_classes 三处地方

3、修改configs/r3det/schedules/schedule_1x.py中训练次数和学习率

4、修改configs/r3det/r3det_r50_fpn_2x_CustomizeImageSplit.py中两个interval，这个是设置权重等文件保存的频率，batch size在

r/configs/r3det/datasets/dotav1_rotation_detection修改samples_per_gpu，里面也要修改输入图片的大小和padding等信息。

5、修改changer3det.py中的num_class，并运行生成新权重

6、修改configs/r3det/r3det_r50_fpn_2x_CustomizeImageSplit.py中load_from=新生成权重

5、python tools/train.py configs/r3det/r3det_r50_fpn_2x_CustomizeImageSplit.py

6、python demo/image_demo.py demo/2.png configs/r3det/r3det_r50_fpn_2x_CustomizeImageSplit.py work_dirs/r3det_r50_fpn_2x_20200616/epoch_50.pth --score-thr 0.7
