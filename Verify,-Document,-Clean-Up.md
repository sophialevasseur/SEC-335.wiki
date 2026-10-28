## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-10-%E2%80%90-Linux-Initial-Access)

# Verification checklist
Work down this list before you write anything up. Each row should be true on your own ws container.


| Check | Command or Action | Expected Result |
| -- | -- | -- |
| ELF payload session | Meterpreter session from Lesson 2 | Session open on your ws-NN container |
| Enumeration table | Lesson 2 table | Six rows filled with Y/N and notes |
| Backdoored .deb | Install output and your C2 handler | Install stays silent, session arrives |
| ssh_login session | Metasploit module from Lesson 4 | Shell or session open as a course user |
| Payload removed | sudo rm /dev/shm/runrun | No runrun left under /dev/shm |
| No strays | ps aux on your container | No leftover payload processes |

# Clean up before you leave
Take down what you built. Remove the payload file, close your sessions, and stop any handler still listening. If the backdoored package is still installed on your container, remove it or reinstall the clean copy from the .deb.bk backup. Then check ps for anything you left running.

