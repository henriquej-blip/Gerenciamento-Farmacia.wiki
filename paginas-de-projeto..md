# Documento de Visão
## Sistema de Monitoramento e Controle de Rede Wi-Fi

---

# 1. Introdução

Este documento apresenta a visão geral do sistema de monitoramento e controle de dispositivos conectados a uma rede Wi-Fi.

O sistema tem como objetivo permitir que o administrador da rede visualize os dispositivos conectados, identifique dispositivos desconhecidos e aplique ações administrativas como bloqueio ou suspensão de acesso à internet.

---

# 2. Problema

Atualmente, muitas redes domésticas ou institucionais enfrentam problemas relacionados ao compartilhamento indevido da senha da rede Wi-Fi. Isso pode gerar:

- excesso de dispositivos conectados
- redução da velocidade da internet
- dificuldade de identificar quem está utilizando a rede
- acesso não autorizado

O sistema proposto busca resolver esse problema permitindo maior controle sobre os dispositivos conectados.

---

# 3. Partes Interessadas

| Parte Interessada | Descrição |
|---|---|
| Administrador da rede | Responsável por gerenciar dispositivos conectados |
| Usuários autorizados | Pessoas que possuem permissão para usar a rede |
| Desenvolvedor | Responsável pelo desenvolvimento e manutenção do sistema |

---

# 4. Visão Geral do Produto

O sistema atuará como uma ferramenta de monitoramento da rede local, permitindo identificar dispositivos conectados por meio de informações como endereço IP e MAC Address.

O administrador poderá classificar dispositivos como conhecidos ou desconhecidos e aplicar ações de controle.

---

# 5. Recursos do Sistema

O sistema deverá oferecer as seguintes funcionalidades:

- Escanear a rede Wi-Fi
- Listar dispositivos conectados
- Identificar dispositivos por IP e MAC Address
- Nomear dispositivos conhecidos
- Bloquear dispositivos desconhecidos
- Suspender temporariamente o acesso à internet
- Consultar histórico de conexões

---

# 6. Diagrama de Caso de Uso

O diagrama de caso de uso representa as interações entre o administrador da rede e o sistema.

**Ator principal:**

Administrador da rede

**Casos de uso principais:**

- Escanear rede
- Visualizar dispositivos
- Identificar dispositivo
- Nomear dispositivo
- Bloquear dispositivo
- Suspender acesso
- Consultar histórico

---

<img width="617" height="542" alt="Captura de tela 2026-03-06 131829" src="https://github.com/user-attachments/assets/c14dd837-9dcf-4008-ac5e-6992da92e27f" />

---

# 7. Descrição dos Casos de Uso

| Caso de Uso | Descrição |
|---|---|
| Escanear Rede | O sistema verifica quais dispositivos estão conectados à rede |
| Visualizar Dispositivos | Mostra todos os dispositivos encontrados |
| Identificar Dispositivo | Exibe informações como IP e MAC Address |
| Nomear Dispositivo | Permite atribuir um nome ao dispositivo |
| Bloquear Dispositivo | Impede que o dispositivo acesse a internet |
| Suspender Acesso | Remove temporariamente o acesso à internet |
| Consultar Histórico | Mostra o histórico de conexões do dispositivo |

---

# 8. Diagrama de Classes

O diagrama abaixo apresenta a estrutura de classes do sistema.

<img width="1006" height="668" alt="Captura de tela 2026-03-06 160241" src="https://github.com/user-attachments/assets/32fae544-b2fc-40a1-8304-f5157dcb7711" />

---

## 8.1 Catálogo de Classes

| Classe | Descrição | Atributos Principais | Métodos |
|------|---------|--------------------|-------|
| Usuario | Superclasse que representa qualquer usuário do sistema | nome, email, senha, nivelAcesso | + login(email:String, senha:String) : boolean <br> + logout() : void |
| Administrador | Subclasse responsável por gerenciar a rede | id_admin | + escanearRede() : List<Dispositivo> <br> + bloquearDispositivo(mac:String) : boolean <br> + suspenderAcesso(mac:String) : boolean <br> + consultarHistorico(mac:String) : List<HistoricoConexao> |
| Rede | Representa a rede Wi-Fi monitorada | id_rede, nome_rede, ip_gateway | + listarDispositivos() : List<Dispositivo> <br> + atualizarRede() : boolean |
| Dispositivo | Representa qualquer aparelho conectado à rede | id_dispositivo, ip, mac, nome, status | + identificar() : String <br> + alterarNome(nome:String) : boolean <br> + atualizarStatus(status:String) : void |
| ScannerRede | Responsável por escanear a rede e detectar dispositivos | faixa_ip, data_scan | + iniciarScan() : List<Dispositivo> <br> + detectarDispositivos() : List<Dispositivo> |
| HistoricoConexao | Registra conexões de dispositivos | data_conexao, duracao | + registrarConexao(dispositivo:Dispositivo) : void <br> + consultarHistorico(mac:String) : List<HistoricoConexao> |
| Bloqueio | Representa bloqueio aplicado a um dispositivo | data_inicio, data_fim, motivo | + bloquear(mac:String) : boolean <br> + desbloquear(mac:String) : boolean |
| Notificacao | Responsável por enviar notificações ao administrador | id_notificacao, mensagem, dataHora, status | + enviarNotificacao(mensagem:String) : boolean <br> + marcarComoLida() : void |

---

# 8.2 Dicionário de Dados

| Classe | Atributo | Tipo | Descrição | Regras |
|------|--------|----|---------|------|
| Usuario | nome | String | Nome do usuário | Obrigatório |
| | email | String | Email do usuário | Único |
| | senha | String | Senha de acesso | Obrigatório |
| | nivelAcesso | String | Nível de permissão | Obrigatório |
| Dispositivo | id_dispositivo | int | Identificador do dispositivo | Obrigatório |
| | ip | String | Endereço IP | Obrigatório |
| | mac | String | Endereço MAC | Único |
| | nome | String | Nome do dispositivo | Opcional |
| | status | String | Estado do dispositivo | Obrigatório |
| Rede | id_rede | int | Identificador da rede | Obrigatório |
| | nome_rede | String | Nome da rede Wi-Fi | Obrigatório |
| | ip_gateway | String | IP do gateway | Obrigatório |
| HistoricoConexao | data_conexao | Date | Data da conexão | Obrigatório |
| | duracao | Time | Tempo conectado | Opcional |
| Bloqueio | data_inicio | Date | Início do bloqueio | Obrigatório |
| | data_fim | Date | Fim do bloqueio | Opcional |
| | motivo | String | Motivo do bloqueio | Opcional |
| Notificacao | id_notificacao | int | Identificador da notificação | Obrigatório |
| | mensagem | String | Mensagem enviada | Opcional |
| | dataHora | Date | Data da notificação | Obrigatório |
| | status | String | Estado da notificação | Obrigatório |

---

# 9 Estrutura do projeto.
## 9.1 Estrutura de Pastas do Projeto:
<img width="731" height="579" alt="Captura de tela 2026-03-06 160743" src="https://github.com/user-attachments/assets/84e15129-1643-4ce7-aa56-47f8a32d0d70" />

---

### Sequencia documentada.
<img width="670" height="588" alt="Captura de tela 2026-03-06 161539" src="https://github.com/user-attachments/assets/dbbacd7e-7ef7-4cf8-922a-b2effc2bb9c3" />
<img width="670" height="588" alt="Captura de tela 2026-03-06 161606" src="https://github.com/user-attachments/assets/6daf73df-9637-43bc-a0ed-7bbe10431f05" />
<img width="670" height="588" alt="Captura de tela 2026-03-06 161624" src="https://github.com/user-attachments/assets/1fc48907-dedf-40e3-b1e5-d2cd0cde42e9" />
<img width="670" height="588" alt="Captura de tela 2026-03-06 161641" src="https://github.com/user-attachments/assets/535a2bb1-0d9f-4182-b61a-f20a1b764b73" />


---

# 10. Restrições

O sistema deverá:

- funcionar em dispositivos móveis ou computadores
- utilizar identificação por MAC Address
- registrar dispositivos detectados na rede
- permitir apenas ações administrativas pelo administrador