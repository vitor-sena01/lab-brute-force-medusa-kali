# Auditoria defensiva de autenticacao em laboratorio

Projeto de estudo sobre tentativas de autenticacao automatizadas e como reduzir
o risco de ataques de forca bruta. O escopo foi adaptado para documentar os
conceitos, validar controles defensivos e observar os registros sem fornecer
procedimentos para executar password spraying ou tentativas automatizadas de
senhas.

> **Uso autorizado:** mantenha as VMs em uma rede isolada, use apenas contas
> descartaveis e dados ficticios, e nao exponha os servicos do laboratorio a
> redes publicas ou corporativas. Este repositorio nao inclui wordlists,
> comandos de ataque nem scripts para automatizar tentativas de login.

## Objetivos

- Entender, em nivel conceitual, como tentativas repetidas de autenticacao
  ameacam servicos FTP, SMB e formularios web.
- Montar um laboratorio isolado com Kali Linux e uma VM vulneravel.
- Verificar configuracoes defensivas e confirmar que eventos de autenticacao
  ficam registrados.
- Propor mitigacoes e documentar evidencias sem coletar ou publicar senhas.

## Arquitetura do laboratorio

| Maquina | Funcao | Rede |
| --- | --- | --- |
| Kali Linux | Estacao de analise e observacao | Host-only |
| Metasploitable 2 ou VM equivalente | Alvo de estudo, sem dados reais | Host-only |
| DVWA | Aplicacao web vulneravel, local ou na VM de estudo | Acessivel somente pela rede do laboratorio |

Use uma rede **host-only** no VirtualBox, sem adaptador em modo bridge. Desative
adaptadores que nao sejam necessarios, crie snapshots antes das mudancas e
restaure-os ao terminar. Se precisar baixar atualizacoes, faca isso antes de
iniciar os testes e depois mantenha o laboratorio isolado. Nunca reutilize
senhas pessoais.

## Preparacao

1. Instale o VirtualBox e obtenha as imagens de fontes oficiais.
2. Crie uma rede host-only no VirtualBox e conecte somente as VMs do laboratorio.
3. Instale Kali Linux e importe Metasploitable 2 (ou escolha uma VM de treino
   equivalente). Mantenha os servicos de teste desligados ate a rede estar
   isolada.
4. Configure DVWA seguindo a documentacao oficial. Use apenas credenciais
   ficticias e nao publique arquivos de configuracao que contenham segredos.
5. Registre a versao das imagens, a topologia e as configuracoes relevantes.

## Roteiro defensivo

Para cada servico, registre a configuracao inicial, aplique as mitigacoes e
compare os resultados. A verificacao deve ser feita por configuracao
administrativa, testes locais do proprio aplicativo ou revisao dos logs. Nao
execute listas de senhas contra servicos.

### FTP

- **Risco estudado:** senhas fracas ou reutilizadas podem permitir acesso
  indevido; FTP tradicional tambem pode transmitir credenciais sem criptografia.
- **Verificar:** se FTP esta habilitado, se o acesso anonimo esta desativado e
  se o servidor registra autenticacoes malsucedidas.
- **Mitigar:** prefira SFTP ou um protocolo seguro equivalente; desative FTP
  simples e acesso anonimo; limite origens de rede e privilegios das contas.

### DVWA / formulario web

- **Risco estudado:** formularios sem limitacao podem aceitar muitas tentativas;
  mensagens diferentes para usuario inexistente e senha incorreta podem
  facilitar descoberta de contas.
- **Verificar:** revise as configuracoes de limitacao de tentativas, os eventos
  de autenticacao e a uniformidade das mensagens de erro. Use os testes
  automatizados fornecidos pela aplicacao, se disponiveis.
- **Mitigar:** aplique limitacao de taxa e atrasos progressivos, MFA, senhas
  unicas e fortes, alertas para comportamento anomalo e mensagens de erro
  genericas. Evite bloqueios permanentes que possam ser abusados para negar
  servico.

### SMB

- **Risco estudado:** contas previsiveis, protocolos legados e compartilhamentos
  permissivos ampliam o impacto de credenciais comprometidas.
- **Verificar:** revise a politica de senha e bloqueio, contas habilitadas,
  compartilhamentos, versoes de protocolo e registros de autenticacao.
- **Mitigar:** desative SMBv1 e acesso convidado quando nao forem necessarios;
  restrinja SMB a redes e hosts autorizados; aplique menor privilegio, MFA onde
  suportado, senhas unicas e monitoramento de falhas de autenticacao.

## Registro dos resultados

Preencha uma linha por servico. Nao inclua nomes de usuario reais, senhas,
tokens, enderecos publicos ou dados pessoais.

| Servico | Estado inicial | Controle verificado | Evidencia | Resultado apos mitigacao |
| --- | --- | --- | --- | --- |
| FTP | A preencher | A preencher | A preencher | A preencher |
| DVWA | A preencher | A preencher | A preencher | A preencher |
| SMB | A preencher | A preencher | A preencher | A preencher |

Para cada evidencia, anote data, versao do software, configuracao observada e
resultado. Se usar capturas de tela, remova dados identificaveis antes de
publica-las. Nao publique arquivos de log brutos sem revisao.

## Conclusao

O principal aprendizado e que a defesa nao depende de uma unica medida.
Reduzir a superficie exposta, fortalecer autenticacao, limitar tentativas,
registrar eventos e revisar alertas em conjunto diminui a probabilidade e o
impacto de abuso de credenciais. A validacao deve ocorrer em ambiente
controlado, com contas ficticias e sem tentativa automatizada de senhas.

## Referencias

- [Kali Linux](https://www.kali.org/)
- [DVWA](https://github.com/digininja/DVWA)
- [Medusa - projeto no GitHub](https://github.com/jmk-foofus/medusa)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [VirtualBox User Manual](https://www.virtualbox.org/manual/)


# lab-brute-force-medusa-kali

# OBS: Projeto feito sem o virtualbox , rodado em WSL2
