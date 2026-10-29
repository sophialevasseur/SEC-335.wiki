## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Living-Off-the-Land-on-Linux-%E2%80%90-Host-Enumeration)


# Directions: 
* After completing all enumeration commands, compress all output files into one archive using each of these compression tools from the "Lab Environment Setup."

1. First we are going to create a file: 
```
vim enumeration_discovery.sh
```

2. Write your script with all 32 commands:
   * [enumeration_discovery.sh](https://github.com/sophialevasseur/SEC-335/blob/main/Week%209/enumeration_discovery.sh)

3. Running the script:
```
./enumeration_discovery.sh
```
<img width="172" height="49" alt="image" src="https://github.com/user-attachments/assets/2a6e7363-e0e2-44c7-8010-9bbdb29a2e36" />

***
<img width="381" height="187" alt="image" src="https://github.com/user-attachments/assets/7bdda2db-5ec1-4275-89a7-3a02b2335513" />

4. Create archiving
```
rm -rf /tmp/submit
mkdir -p /tmp/submit && cp ~/command_output/*.txt /tmp/submit/
tar -czvf ~/command_output.tar.gz -C /tmp submit
```

<img width="286" height="200" alt="image" src="https://github.com/user-attachments/assets/797b6f39-3663-4a6e-94a5-ca314e1dd743" />

5. Archiving the directory directly
```
tar -czvf ~/command_output.tar.gz -C ~ command_output
```

<img width="258" height="191" alt="image" src="https://github.com/user-attachments/assets/7ab515c4-50f5-43ae-b74c-134520c0a9c7" />


6. Verifying the archive
```
ls -lh ~/command_output.tar.gz
tar -tzf ~/command_output.tar.gz | wc -l
mkdir -p /tmp/extract_test && tar -xzf ~/command_output.tar.gz -C /tmp/extract_test
```
<img width="584" height="146" alt="image" src="https://github.com/user-attachments/assets/ec198bb9-acdd-4fd9-9016-e6994112de02" />

***
<img width="646" height="102" alt="image" src="https://github.com/user-attachments/assets/9b9c8bfe-d907-4b9d-9e92-c605bfd57cf1" />

