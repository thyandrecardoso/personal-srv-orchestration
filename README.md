### Synology DSM (`x86_64`)

```sh
git clone https://github.com/belerophon/personal-srv-orchestration.git ~/personal-srv-orchestration
cd ~/personal-srv-orchestration
cp .env.example .env
# Edit .env and pre-create bind-mounted host directories under DATA_VOLUME_BASE_PATH
sudo docker compose -f docker-compose-dsm.yml up -d
```

### ARM64 (Legacy)

```sh
sudo docker compose -f docker-compose-arm64v8.yml up -d
```
