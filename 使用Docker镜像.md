可使用以下指令直接运行JavSP：
```sh
podman run -it --rm \
  --network="host" \
  -v <DIRECTORY_TO_SCRAPE>:<SCANNER.INPUT_DIRECTORY> \
  -v <YOUR_CONFIG_FILE.YML>:/app/config.yml\
  ghcr.io/yuukiy/javsp:master
```

- VPN如果需要使用host机器的VPN（比如`127.0.0.1:PORT`)，则需要传入`--network="host"`，否则可以省略
- `<DIRECTORY_TO_SCRAPE>`：host机器上需要刮削的目录
- `<SCANNER.INPUT_DIRECTORY>`：和配置文件中的`scanner.input_directory`保持一致
- `<YOUR_CONFIG_FILE.YML>`：host机器上配置文件所在的路径
