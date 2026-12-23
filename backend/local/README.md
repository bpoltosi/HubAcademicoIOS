# Ambiente local Docker — Node-RED + CouchDB

Este Compose prepara os serviços locais para a prova da Issue #13. O CouchDB é uma instância local separada; não replica, sincroniza nem altera o IBM Cloudant Lite remoto.

## Preparação

1. Instale Docker Desktop com backend WSL 2 no Windows 10.
2. Nesta pasta, copie .env.example para .env.
3. Troque COUCHDB_PASSWORD e NODE_RED_CREDENTIAL_SECRET por valores fortes e diferentes.
4. Inicie os serviços:

```powershell
docker compose up -d
docker compose ps
```

5. Verifique CouchDB em http://localhost:5984/_up e Node-RED em http://localhost:1880.

O Node-RED inicia vazio; o fluxo existente usa CloudantPlus e ainda não foi adaptado para CouchDB. Não importe o fluxo de produção esperando que ele funcione no CouchDB. A adaptação REST/Mango e seus testes são a próxima etapa da prova.

## Criar banco descartável

No PowerShell, depois de carregar as variáveis do arquivo .env na sessão, crie o banco local:

```powershell
$envFile = Get-Content .env
$envMap = @{}
$envFile | Where-Object { $_ -match '^[A-Z_]+=' } | ForEach-Object {
  $parts = $_ -split '=', 2
  $envMap[$parts[0]] = $parts[1]
}
$pair = "$($envMap.COUCHDB_USER):$($envMap.COUCHDB_PASSWORD)"
$basic = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
Invoke-RestMethod -Method Put -Uri "http://localhost:5984/hub-academico-local" -Headers @{ Authorization = "Basic $basic" }
```

Uma resposta de criação confirma que o banco descartável existe. Não use dados reais nesta fase.

## Acesso pelo iPhone

Por padrão, as portas ficam ligadas somente a 127.0.0.1. Isso é intencional: o editor Node-RED não deve ser exposto na rede sem autenticação.

Para o teste físico via Wi-Fi será necessário preparar acesso LAN com firewall restrito ao iPhone e autenticação do editor/API antes de alterar NODERED_BIND no .env. Não exponha 1880 ou 5984 à internet.

## Persistência e encerramento

- couchdb_data preserva os documentos do CouchDB.
- nodered_data preserva configurações e fluxos do Node-RED.
- Parar sem apagar dados: docker compose down.
- Apagar também os volumes (destrutivo): docker compose down -v. Não execute se precisar preservar a base local.

## Importante

- Cloudant Lite continua remoto e intacto.
- O serviço CouchDB local não é uma instância Cloudant Lite.
- O pacote node-red-contrib-cloudantplus não está presumido como compatível com CouchDB.
- Use somente fixtures sintéticas e banco descartável até concluir a ADR.
