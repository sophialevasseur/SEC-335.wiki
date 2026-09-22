## [Main Doc😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration)

<img width="633" height="226" alt="image" src="https://github.com/user-attachments/assets/a11cf3c7-726a-4dc1-944c-3868011f94cc" />

***
# 🌲Task 3: Archive Decompression and Verification🌲
## 🌹0.5. Complete the downloads from the pre-req🌹
   * `sudo apt install p7zip-full -y`
   * `sudo apt install cabextract -y`
<img width="474" height="174" alt="image" src="https://github.com/user-attachments/assets/8740dd97-7dab-4d1f-939b-3e67dfc0ed64" />

*** 
<img width="669" height="404" alt="image" src="https://github.com/user-attachments/assets/3baefdde-5657-4813-b63c-450d189fd7b8" />

## 🌹1. Decompress each archive on your Kali/C2 server🌹
* First we are going to create the destination folders: 
   * `mkdir -p ~/Desktop/tar_output ~/Desktop/7z_output ~/Desktop/pscompress_output ~/Desktop/cab_output`
<img width="674" height="105" alt="image" src="https://github.com/user-attachments/assets/01134982-a6f4-4d09-8fe2-c5e8a3dbeb89" />

* We will then decompress archives on our Kali machine: 
   * `cd ~/tmp`
   * `unzip enum_out_7z.zip -d ~/Desktop/7z_output/`
   * `unzip enum_output_pscompress.zip -d ~/Desktop/pscompress_output/`
   * `cabextract enum_output.cab -d ~/Desktop/cab_output/`
   * `tar -xzvf enum_out.tar.gz -C ~/Desktop/tar_output/`
<img width="980" height="186" alt="image" src="https://github.com/user-attachments/assets/8bc52fdc-e38b-4f94-8c26-e9fa4dc66b07" />

***
<img width="455" height="247" alt="image" src="https://github.com/user-attachments/assets/80122cf7-f8fc-4337-a748-4ca85bbd0b33" />

***
<img width="496" height="256" alt="image" src="https://github.com/user-attachments/assets/0c2a4dfb-808d-4685-b773-bf2edbf097d1" />

***
<img width="443" height="266" alt="image" src="https://github.com/user-attachments/assets/3d89b706-9996-4151-811a-a0026e286276" />

***
<img width="373" height="232" alt="image" src="https://github.com/user-attachments/assets/a779716b-debb-4343-bac0-10c8f093e45d" />


## 🌹2. Create a video showing🌹
   * Each decompression command running
   * The extracted files
   * One file from each archive opened and readable
