Laboratório de auditoria com Kali Linux, Medusa e DVWA

Projeto prático de estudo sobre autenticação e auditoria de serviços em um ambiente local controlado. O laboratório foi montado com Kali Linux e Metasploitable 2 no VirtualBox; o DVWA foi executado em Docker no Kali.

> **Escopo:** todos os testes descritos aqui foram direcionados às VMs locais do laboratório. Não use estas técnicas contra sistemas, contas ou redes sem autorização explícita.

## Objetivos

- Identificar serviços FTP e SMB disponíveis na VM vulnerável.
- Conhecer o uso do Medusa com listas pequenas de teste.
- Iniciar o DVWA localmente com Docker Compose e observar uma tentativa de login sem sucesso.
- Registrar resultados e relacioná-los a medidas de prevenção.

## Ambiente

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VM VirtualBox |
| Máquina de auditoria | Kali Linux 2026.3, VM 64-bit |
| Alvo de laboratório | Metasploitable 2 |
| Rede das VMs | Rede virtual isolada, endereçamento manual |
| IP do Kali | `192.168.77.10` |
| IP do Metasploitable 2 | `192.168.77.20` |
| DVWA | Docker Compose 2.40.3-3, endereço local `http://localhost:4280` |

Os endereços acima pertencem à rede de laboratório configurada para este exercício. A VM vulnerável não deve ser conectada a uma rede pública ou doméstica.

## Preparação

1. Configure Kali e Metasploitable 2 no VirtualBox para usar a mesma rede isolada.
2. Atribua endereços IP distintos na mesma sub-rede e confirme que as VMs se comunicam.
3. Instale Docker e Docker Compose no Kali.
4. Baixe o [DVWA oficial](https://github.com/digininja/DVWA) e inicie os serviços:

   ```bash
   git clone https://github.com/digininja/DVWA.git
   cd DVWA
   sudo docker compose up -d
   ```

5. Acesse `http://localhost:4280` no navegador do Kali.

## Testes e resultados

### Descoberta de FTP

Comando utilizado:

```bash
nmap -sV -p 21 192.168.77.20
```

**Resultado observado:** o host respondeu e a porta `21/tcp` estava aberta. O serviço foi identificado como FTP `vsftpd 2.3.4`.

### Descoberta de SMB

Comando utilizado:

```bash
nmap -sV -p 139,445 192.168.77.20
```

**Resultado observado:** as portas `139/tcp` e `445/tcp` estavam abertas. O Nmap identificou Samba, na faixa reportada como `3.X–4.X`.

### Verificações controladas com Medusa

Foram feitas verificações com o módulo FTP e com o módulo `smbnt`, apontando para `192.168.77.20`. Os registros visíveis mostram um usuário de teste e duas senhas de exemplo avaliadas em cada serviço. **As capturas não mostram uma autenticação bem-sucedida**; portanto, o resultado documentado é que nenhuma combinação válida foi encontrada nas tentativas registradas. Os valores de teste foram omitidos deste README.

### DVWA

O Docker Compose iniciou os serviços do DVWA e do banco de dados, com os containers indicados como iniciados. O DVWA abriu em `http://localhost:4280/login.php`. Uma tentativa de login foi recusada, conforme a mensagem “Login failed”. Isso confirma que a página de login estava acessível, mas não demonstra acesso autenticado.

O módulo HTTP padrão do Medusa não automatiza necessariamente o formulário de login do DVWA. Este projeto registra a abertura e a tentativa manual observada, sem afirmar que houve automação do formulário.

## Evidências

As capturas originais estão na pasta [`evidencias/`](evidencias/):

- [Instalação do Docker no Kali](evidencias/Instalando%20o%20docker%20no%20Kali.png)
- [Versão do Docker Compose](evidencias/Vers%C3%A3o%20do%20docker.png)
- [Inicialização do DVWA](evidencias/Iniciando%20DVWA.png)
- [Acesso à tela de login do DVWA](evidencias/Acessando%20DVWA.png)
- [Tentativa de login recusada no DVWA](evidencias/falha%20no%20login%20DVWA.png)
- [Verificação da porta FTP](evidencias/Verificando%20porta%20FTP.png)
- [Teste de lista no FTP](evidencias/Teste%20de%20wordlists.png)
- [Verificação das portas SMB](evidencias/Verificando%20porta%20SMB.png)
- [Verificação SMB com Medusa](evidencias/Autentica%C3%A7%C3%A3o%20no%20SMB.png)

## Recomendações de mitigação

- Use senhas únicas e fortes; evite reutilização de credenciais.
- Aplique limitação de tentativas, atrasos progressivos e bloqueio temporário conforme a política do ambiente.
- Habilite MFA nos serviços compatíveis.
- Monitore logs de autenticação e alerte sobre falhas repetidas ou padrões incomuns.
- Desative serviços não utilizados e restrinja os serviços necessários a redes e origens autorizadas.
- Mantenha sistemas e serviços atualizados e substitua protocolos legados quando possível.

## Limitações

- Os testes de FTP e SMB registrados usaram apenas um usuário de teste e duas senhas de exemplo; não representam uma auditoria completa.
- Não foi registrada autenticação válida nos testes Medusa mostrados.
- O teste de DVWA documentado foi uma tentativa manual recusada, não um teste automatizado de formulário.
- As versões identificadas pelo Nmap são resultados de detecção de serviço e podem não corresponder a todos os componentes instalados.

## Autoria

GitHub: [@rfricardoferraz](https://github.com/rfricardoferraz)  
