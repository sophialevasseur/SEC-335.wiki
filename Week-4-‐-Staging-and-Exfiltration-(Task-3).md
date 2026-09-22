## [Main Doc😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration)

<img width="633" height="226" alt="image" src="https://github.com/user-attachments/assets/a11cf3c7-726a-4dc1-944c-3868011f94cc" />

***
# 🌲Task 3: Archive Decompression and Verification🌲
## 🌹0.5. Complete the downloads from the pre-req🌹
   * `sudo apt install p7zip-full -y`
   * `sudo apt install cabextract -y`

## 🌹1. Decompress each archive on your Kali/C2 server🌹
* First we are going to make the destination folders: 
   * `mkdir -p ~/Desktop/tar_output ~/Desktop/7z_output ~/Desktop/pscompress_output ~/Desktop/cab_output`
* We will then decompress archives on our Kali machine: 
   * `cd ~/Desktop`
   * `unzip enum_out_7z.zip -d ~/Desktop/7z_output/`
   * `unzip enum_output_pscompress.zip -d ~/Desktop/pscompress_output/`
   * `cabextract enum_output.cab -d ~/Desktop/cab_output/`
   * `tar -xzvf enum_out.tar.gz -C ~/Desktop/tar_output/`

## 🌹2. Create a video showing🌹
   * Each decompression command running
   * The extracted files
   * One file from each archive opened and readable
