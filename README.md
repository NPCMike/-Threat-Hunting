# 基於 MCP 的 Wazuh × LLM 威脅狩獵實作

> 方景玄 412580072

> 前提為期中作業已完成 Windows 10/11 (靶機)、Suricata (IDS)、Wazuh (SIEM) 的建置

## 架構概念

Wazuh Manager + Indexer → MCP Server → LLM Client

## 安裝與啟動 (Docker)

### 1) 拉取 image
記得先開啟 Docker Desktop。

![docker desktop](docker.png)

```powershell
docker pull ghcr.io/gbrigandi/mcp-server-wazuh:latest
```

### 2) 準備 .env
`.env` 放在 `mcp-server-wazuh/.env`。

![env](env.png)

```env
WAZUH_API_HOST=**Wazuh VM 的 IP**
WAZUH_API_USERNAME=wazuh
WAZUH_API_PASSWORD=A
WAZUH_INDEXER_USERNAME=admin
WAZUH_INDEXER_PASSWORD=B
```
AB可透過以下兩個指令可查到PASSWORD

```bash
sudo tar -axf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt -O | grep -P "\'wazuh\'" -A 1

sudo tar -axf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt -O | grep -P "\'admin\'" -A 1
```


## Claude Desktop MCP 結合

Claude Desktop 設定：

> 路徑：%APPDATA%\Claude\claude_desktop_config.json

```json
{
  "preferences": {
    "menuBarEnabled": false
  },
  "mcpServers": {
    "wazuh": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "--env-file",
        "C:\\Users\\user\\Threat_Hunting\\mcp-server-wazuh\\.env",
        "--entrypoint",
        "/app/mcp-server-wazuh",
        "ghcr.io/gbrigandi/mcp-server-wazuh:latest"
      ],
      "env": {}
    }
  }
}
```

json 寫好後，要**完全**關閉 claude desktop

重啟後會看到
![claude](claude.png)

最後就可以透過自然語言去詢問了
![done](done.png)