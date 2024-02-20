1. Download package at Release page [Link](https://github.com/muonpi-kr/muondetector/releases)
2. Move the package(`*.deb`) the directory /tmp
3. Install with command `sudo apt install ./filename.deb`
4. Run `muondetector-daemon` for testing.
5. If you want to make the daemon as system-service, use `sudo systemctl enable muondetector-daemon.service`