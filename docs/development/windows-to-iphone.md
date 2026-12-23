# Desenvolver no Windows 10 e instalar no iPhone

Issue #14 — dispositivo de referência: iPhone SE (3ª geração); mínimo do projeto: iOS 17.

## Limites

- VS Code no Windows serve para editar Swift, YAML e documentação.
- SweetPad depende de macOS e Xcode; não compila iOS nativamente no Windows.
- A compilação ocorre no GitHub Actions em runner macOS com Xcode.
- O workflow gera um IPA não assinado. Ele não instala diretamente: AltServer/AltStore no Windows precisa realizar assinatura local durante a instalação, se pacote, conta e perfil forem aceitos.
- O runner GitHub não tem acesso físico ao iPhone.
- Não são necessários Apple ID, senha, certificado privado ou provisioning profile no GitHub Actions.

## 1. Gerar o IPA

1. Abra o repositório no GitHub e entre em Actions.
2. Selecione “iOS — build IPA para instalação de teste”.
3. Clique em Run workflow, escolha Release e inicie.
4. Aguarde o job terminar e baixe o artefato HubAcademico-IPA-...
5. Extraia o ZIP e confira BUILD-INFO.txt e HubAcademico-unsigned.ipa.sha256.
6. Guarde o SHA do commit junto ao resultado do teste.

Se a compilação falhar, registre a primeira mensagem de erro relevante. Não resolva adicionando certificados ou segredos ao repositório.

## 2. Preparar Windows 10 e iPhone

1. Instale iTunes e iCloud diretamente do site da Apple, não pelas versões da Microsoft Store, seguindo o guia oficial do AltStore para Windows.
2. Instale AltServer a partir de https://altstore.io/ e execute-o no Windows.
3. Conecte o iPhone por USB, desbloqueie-o e confirme “Confiar neste computador”.
4. No iTunes, confirme que o aparelho aparece. Ative sincronização por Wi-Fi se desejar.
5. Use o ícone do AltServer na área de notificação para instalar AltStore no iPhone e conclua a autenticação solicitada pelo próprio AltServer.
6. No iPhone, abra Ajustes → Geral → VPN e Gerenciamento de Dispositivo (o nome pode variar) e confie no perfil de desenvolvedor, se solicitado.

Nunca envie Apple ID, senha ou código de autenticação neste repositório, Issue, PR ou log.

## 3. Instalar o IPA de teste

1. Transfira HubAcademico-unsigned.ipa para o iPhone por Arquivos/iCloud Drive ou outro meio confiável.
2. Abra AltStore no iPhone, entre em My Apps e use o botão + para selecionar o IPA.
3. Mantenha AltServer aberto no Windows e o iPhone conectado/confiável; a assinatura e instalação devem ocorrer localmente pelo fluxo AltStore.
4. Se a importação/instalação falhar, registre a mensagem exata. Verifique atualização do AltStore/AltServer, conta, perfil e identificadores.
5. Não marque instalação como concluída até abrir o app no iPhone.

A aceitação de IPA não assinado pelo AltStore precisa ser comprovada na primeira execução. Se falhar, registrar o bloqueio e avaliar outro pacote/fluxo de assinatura local; não adicionar signing secrets ao CI.

## 4. Validar no aparelho

Antes do teste, registre modelo iPhone SE (3ª geração), versão exata do iOS, versão/build e SHA do commit indicados em BUILD-INFO.txt.

Roteiro:
- [ ] App instala e abre.
- [ ] Bundle ID permanece br.ufsm.ctism.hubacademico.
- [ ] Navegação inicial e busca funcionam.
- [ ] Modo local/demonstração abre sem backend.
- [ ] Com backend local na mesma Wi-Fi, testar URL Node-RED configurada no app.
- [ ] Registrar erros/capturas sem dados pessoais.

Testes funcionais são manuais no iPhone físico. Não exigir simulador como critério de aceite.

## 5. Atualizar e renovar

1. Gere nova execução manual do workflow e baixe o novo artefato.
2. Instale pelo AltStore e confirme substituição da versão anterior sem perda dos dados locais esperados.
3. Com conta Apple gratuita, apps sideloaded precisam ser renovados periodicamente (comumente a cada 7 dias). Faça refresh pelo AltStore antes do vencimento, com AltServer disponível, e respeite os limites exibidos pelo aplicativo.
4. Registre datas de instalação/renovação e limites de App IDs ou falhas observadas.

AltStore/AltServer não equivale a distribuição permanente por App Store ou TestFlight. Telas e limites podem mudar; confirme a documentação oficial antes de cada rodada.

## Troubleshooting

| Sintoma | Verificação |
|---|---|
| iPhone não aparece | Cabo/USB, desbloqueio, confiança, iTunes e drivers Apple |
| AltStore não instala | AltServer aberto, iTunes/iCloud da Apple, rede e conta |
| IPA não é aceito | Download completo; registrar erro; testar assinatura local e compatibilidade |
| Assinatura expirada | Abrir AltStore e executar refresh com AltServer disponível |
| App instala mas não abre | Registrar iOS, bundle ID e mensagem; revisar compatibilidade e assinatura |
| API não conecta | Mesma Wi-Fi; usar IP LAN, não localhost; conferir firewall e porta 1880 |

## Resultado da prova

- [ ] Build Actions concluída.
- [ ] IPA baixado e checksum conferido.
- [ ] IPA aceito e assinado pelo AltStore/AltServer.
- [ ] App instalado e aberto no iPhone.
- [ ] Bundle ID conferido.
- [ ] Atualização/refresh testados.
- [ ] Limitações documentadas.

Status inicial: procedimento preparado; build e instalação física ainda não executadas.
