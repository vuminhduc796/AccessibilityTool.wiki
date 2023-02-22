Our tool is dependent on several other tools, please make sure that these tools are available on your local machine:

1. [Android Studio](https://developer.android.com/studio). Please make sure that the following SDK tools are installed:
<img width="702" alt="Screen Shot 2023-02-17 at 8 46 22 am" src="https://user-images.githubusercontent.com/68264720/219528539-9ea8f5e1-1abc-4f16-860f-97c4e65a70ca.png">

2. [APKtool](https://ibotpeaches.github.io/Apktool/) 
Version >= 2.7.0

3. Python 3.9 (tested) with following requirements:

```bash
# packages in environment at /Users/vuminhduc796/.conda/envs/AccessibilityTool:
#
# Name                    Version                   Build  Channel
adbutils                  1.0.8                    pypi_0    pypi
androguard                3.3.5                    pypi_0    pypi
aom                       3.5.0                hf0c8a7f_0    conda-forge
apkutils2                 1.0.0                    pypi_0    pypi
appnope                   0.1.3                    pypi_0    pypi
asn1crypto                1.5.1                    pypi_0    pypi
asttokens                 2.2.0                    pypi_0    pypi
atomicwrites              1.4.0                      py_0  
backcall                  0.2.0                    pypi_0    pypi
blas                      1.0                         mkl  
brotlipy                  0.7.0           py39h9ed2024_1003  
bzip2                     1.0.8                h1de35cc_0  
c-ares                    1.18.1               h0d85af4_0    conda-forge
ca-certificates           2022.10.11           hecd8cb5_0  
cached-property           1.5.2                    pypi_0    pypi
cairo                     1.16.0            h904041c_1013    conda-forge
certifi                   2022.12.7        py39hecd8cb5_0  
cffi                      1.15.1           py39hc55c11b_0  
charset-normalizer        2.0.4              pyhd3eb1b0_0  
cigam                     0.0.3                    pypi_0    pypi
click                     8.0.4            py39hecd8cb5_0  
colorama                  0.4.6            py39hecd8cb5_0  
cryptography              38.0.1           py39hf6deb26_0  
decorator                 5.1.1                    pypi_0    pypi
deprecated                1.2.13                   pypi_0    pypi
deprecation               2.1.0                    pypi_0    pypi
executing                 1.2.0                    pypi_0    pypi
expat                     2.5.0                hf0c8a7f_0    conda-forge
ffmpeg                    4.4.2           gpl_h8b4fe81_112    conda-forge
filelock                  3.8.0                    pypi_0    pypi
flit-core                 3.6.0              pyhd3eb1b0_0  
font-ttf-dejavu-sans-mono 2.37                 hab24e00_0    conda-forge
font-ttf-inconsolata      3.000                h77eed37_0    conda-forge
font-ttf-source-code-pro  2.038                h77eed37_0    conda-forge
font-ttf-ubuntu           0.83                 hab24e00_0    conda-forge
fontconfig                2.14.1               h5bb23bf_0    conda-forge
fonts-conda-ecosystem     1                             0    conda-forge
fonts-conda-forge         1                             0    conda-forge
freetype                  2.12.1               hd8bbffd_0  
future                    0.18.2                   pypi_0    pypi
gettext                   0.21.1               h8a4c099_0    conda-forge
giflib                    5.2.1                haf1e3a3_0  
gmp                       6.2.1                he9d5cce_3  
gnutls                    3.7.8                h207c4f0_0    conda-forge
graphite2                 1.3.13            h2e338ed_1001    conda-forge
harfbuzz                  5.3.0                h08f8713_0    conda-forge
hdf5                      1.12.2          nompi_h48135f9_101    conda-forge
icu                       70.1                 h96cf925_0    conda-forge
idna                      3.4              py39hecd8cb5_0  
intel-openmp              2021.4.0          hecd8cb5_3538  
ipython                   8.7.0                    pypi_0    pypi
jasper                    2.0.33               h013e400_0    conda-forge
jedi                      0.18.2                   pypi_0    pypi
jpeg                      9e                   hca72f7f_0  
js2py                     0.71             py39hecd8cb5_0  
jsonlines                 1.2.0                    pypi_0    pypi
krb5                      1.20.1               h049b76e_0    conda-forge
lame                      3.100                h1de35cc_0  
lark                      1.1.2            py39hecd8cb5_0  
lcms2                     2.12                 hf1fd2bf_0  
lerc                      3.0                  he9d5cce_0  
libaec                    1.0.6                he49afe7_0    conda-forge
libblas                   3.9.0              12_osx64_mkl    conda-forge
libcblas                  3.9.0              12_osx64_mkl    conda-forge
libcurl                   7.87.0               h6df9250_0    conda-forge
libcxx                    14.0.6               h9765a3e_0  
libdeflate                1.8                  h9ed2024_5  
libedit                   3.1.20191231         h0678c8f_2    conda-forge
libev                     4.33                 haf1e3a3_1    conda-forge
libffi                    3.4.2                h0d85af4_5    conda-forge
libgfortran               5.0.0           11_3_0_h97931a8_27    conda-forge
libgfortran5              11.3.0              h082f757_27    conda-forge
libglib                   2.74.1               h4c723e1_1    conda-forge
libiconv                  1.17                 hac89ed1_0    conda-forge
libidn2                   2.3.2                h9ed2024_0  
liblapack                 3.9.0              12_osx64_mkl    conda-forge
liblapacke                3.9.0              12_osx64_mkl    conda-forge
libnghttp2                1.51.0               he2ab024_0    conda-forge
libopencv                 4.6.0            py39h743a0d3_4    conda-forge
libpng                    1.6.37               ha441bb4_0  
libprotobuf               3.21.12              hbc0c0cd_0    conda-forge
libsqlite                 3.40.0               ha978bb4_0    conda-forge
libssh2                   1.10.0               h47af595_3    conda-forge
libtasn1                  4.19.0               hb7f2c08_0    conda-forge
libtiff                   4.4.0                h2cd0358_2  
libunistring              0.9.10               h9ed2024_0  
libvpx                    1.11.0               he49afe7_3    conda-forge
libwebp                   1.2.4                h56c3ce4_0  
libwebp-base              1.2.4                hca72f7f_0  
libxml2                   2.10.3               hb9e07b5_0    conda-forge
libzlib                   1.2.13               hfd90126_4    conda-forge
llvm-openmp               15.0.6               h61d9ccf_0    conda-forge
logzero                   1.7.0                    pypi_0    pypi
lxml                      4.9.1                    pypi_0    pypi
lz4-c                     1.9.4                hcec6c5f_0  
matplotlib-inline         0.1.6                    pypi_0    pypi
mkl                       2021.4.0           hecd8cb5_637  
mkl-service               2.4.0            py39h9ed2024_0  
mkl_fft                   1.3.1            py39h4ab4a9b_0  
mkl_random                1.2.2            py39hb2f4e1b_0  
msbase                    0.3.4                    pypi_0    pypi
ncurses                   6.3                  hca72f7f_3  
nettle                    3.8.1                h96f3785_1    conda-forge
numpy                     1.23.5           py39he696674_0  
numpy-base                1.23.5           py39h9cd3388_0  
olefile                   0.46               pyhd3eb1b0_0  
opencv                    4.6.0            py39h6e9494a_4    conda-forge
opencv-python             4.6.0.66                 pypi_0    pypi
openh264                  2.3.1                hf0c8a7f_1    conda-forge
openjdk                   8.0.152              h1de35cc_3  
openssl                   3.0.7                hfd90126_1    conda-forge
p11-kit                   0.24.1               h65f8906_0    conda-forge
packaging                 20.9                     pypi_0    pypi
parso                     0.8.3                    pypi_0    pypi
path                      16.5.0                   pypi_0    pypi
pcre2                     10.40                h1c4e4bc_0    conda-forge
pexpect                   4.8.0              pyhd3eb1b0_3  
pickleshare               0.7.5                    pypi_0    pypi
pillow                    8.4.0            py39h98e4679_0  
pip                       22.3.1           py39hecd8cb5_0  
pixman                    0.40.0               hbcb3906_0    conda-forge
progress                  1.6                      pypi_0    pypi
prompt-toolkit            3.0.33                   pypi_0    pypi
ptyprocess                0.7.0              pyhd3eb1b0_2  
pure-eval                 0.2.2                    pypi_0    pypi
py                        1.11.0                   pypi_0    pypi
py-opencv                 4.6.0            py39h71a6800_4    conda-forge
pyaxmlparser              0.3.27                   pypi_0    pypi
pycparser                 2.21               pyhd3eb1b0_0  
pydot                     1.4.2                    pypi_0    pypi
pyelftools                0.29                     pypi_0    pypi
pygments                  2.13.0                   pypi_0    pypi
pyjsparser                2.7.1            py39hecd8cb5_0  
pyopenssl                 22.0.0             pyhd3eb1b0_0  
pysocks                   1.7.1            py39hecd8cb5_0  
python                    3.9.15          h709bd14_0_cpython    conda-forge
python_abi                3.9                      3_cp39    conda-forge
pytorch                   1.13.1                  py3.9_0    pytorch
pytz                      2022.7           py39hecd8cb5_0  
pyyaml                    5.3.1            py39h9ed2024_1  
readline                  8.2                  hca72f7f_0  
regex                     2022.7.9         py39hca72f7f_0  
requests                  2.27.1             pyhd3eb1b0_0  
requests-file             1.5.1              pyhd3eb1b0_0  
retry                     0.9.2                    pypi_0    pypi
setuptools                65.5.0           py39hecd8cb5_0  
shellingham               1.5.0            py39hecd8cb5_0  
six                       1.16.0             pyhd3eb1b0_1  
sqlite                    3.40.0               h880c91c_0  
stack-data                0.6.2                    pypi_0    pypi
svt-av1                   1.4.1                hf0c8a7f_0    conda-forge
tabulate                  0.9.0                    pypi_0    pypi
termcolor                 1.1.0            py39hecd8cb5_1  
tk                        8.6.12               h5d9f67b_0  
tldextract                3.2.0              pyhd3eb1b0_0  
torchaudio                0.13.1                 py39_cpu    pytorch
torchvision               0.14.1                 py39_cpu    pytorch
traitlets                 5.6.0                    pypi_0    pypi
typer                     0.4.1            py39hecd8cb5_0  
typing_extensions         4.4.0            py39hecd8cb5_0  
tzdata                    2022g                h04d1e81_0  
tzlocal                   2.1              py39hecd8cb5_1  
uiautomator2              2.16.19                  pypi_0    pypi
urllib3                   1.26.13          py39hecd8cb5_0  
wcwidth                   0.2.5                    pypi_0    pypi
wheel                     0.37.1             pyhd3eb1b0_0  
whichcraft                0.6.1                    pypi_0    pypi
wrapt                     1.14.1                   pypi_0    pypi
x264                      1!164.3095           h775f41a_2    conda-forge
x265                      3.5                  hbb4e6a2_3    conda-forge
xmltodict                 0.13.0                   pypi_0    pypi
xz                        5.2.8                h6c40b1e_0  
yaml                      0.2.5                haf1e3a3_0  
zlib                      1.2.13               hfd90126_4    conda-forge
zstd                      1.5.2                hcb37349_0  

```