
# Bem-vindo ao bmchat

![bmchat](https://img.shields.io/badge/status-experimental-orange)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-0BSD-green)

**bmchat** é um cliente de chat estilo Telegram que usa **somente o protocolo Bitmessage** para trocar mensagens, com interface gráfica em Tkinter.

> [!WARNING]
> **Aviso importante — leia antes de usar.**
>
**> O bmchat é um projeto **experimental, em desenvolvimento ativo, sem auditoria de segurança**. Ele pode conter falhas, erros e vulnerabilidades — incluindo bugs que fazem mensagens não chegarem, corrompem dados locais ou expõem mais metadados do que o esperado. Não confie nele para nada em que sua segurança, liberdade ou sustento dependam do sigilo.**

---

## 🌟 Características principais

- **📡 P2P puro** — conversas diretas via rede Bitmessage, sem servidores centrais
- **🔐 Criptografia forte** — ECIES (ECDH + AES-256-CBC + HMAC-SHA256) e ECDSA
- **🖥️ Interface familiar** — estilo Telegram com lista de conversas e bolhas de mensagem
- **🛡️ Prova de trabalho (PoW)** — proteção contra spam integrada
- **🌐 Proxy e darknet** — suporte a Tor e I2P
- **💾 Backup de chaves** — exportação/importação no formato PyBitmessage
- **📋 Diagnóstico completo** — ferramentas de log e relatório para suporte

---

## 📖 Índice

1. [O que é o bmchat](#1-o-que-é-o-bmchat)
2. [Como funciona um mensageiro P2P](#2-como-funciona-um-mensageiro-p2p)
3. [Prova de trabalho (PoW)](#3-prova-de-trabalho-pow)
4. [Instalação e execução](#4-instalação-e-execução)
5. [Primeiros passos](#5-primeiros-passos)
6. [Guia de uso](#6-guia-de-uso)
7. [Onde ficam os dados](#7-onde-ficam-os-dados)
8. [Como funciona por dentro (protocolo)](#8-como-funciona-por-dentro-protocolo)
9. [Estrutura do código](#9-estrutura-do-código)
10. [Suporte](#suporte)
11. [Testes](#10-testes)
12. [Limites e riscos conhecidos](#11-limites-e-riscos-conhecidos)
13. [Versionamento](#12-versionamento)
14. [Solução de problemas](#solução-de-problemas)

---

## 1. O que é o bmchat

É um programa de conversa parecido com o Telegram por fora (lista de conversas, bolhas de mensagem, confirmações de leitura), mas por dentro ele não usa os servidores de nenhuma empresa: ele fala **direto com a rede Bitmessage**, que é mantida pelos próprios usuários.

**Consequências práticas disso:**
- ❌ Não existe cadastro, login, senha ou "esqueci minha senha"
- 🔑 Sua **identidade é um par de chaves criptográficas** — quem tem a chave privada controla o endereço; quem perde, perde para sempre
- 🏢 Não há empresa para reclamar se algo der errado — nem para pedir seus dados de volta

## 2. Como funciona um mensageiro P2P

Num mensageiro comum (WhatsApp, Telegram), suas mensagens passam pelo servidor da empresa, que entrega ao destinatário. Num mensageiro P2P (*peer-to-peer*, "ponta a ponta entre iguais"), **todo mundo conectado é ao mesmo tempo cliente e servidor**:

- **Nós e conexões** — Ao abrir, o bmchat conecta a alguns nós da rede (endereços descobertos por sementes DNS e por outros nós). O rodapé mostra `Rede: E/T` — conexões realmente estabelecidas de tentadas
- **Objetos e inventário** — Tudo na rede (pedidos de chave, chaves, mensagens) é um **objeto**: um bloco de bytes com prazo de validade e prova de trabalho
- **Streams** — A rede é dividida em fluxos numerados; o bmchat usa o stream 1 (padrão)
- **Endereços** — Um endereço `BM-...` embute versão, stream e um resumo das chaves públicas
- **Só P2P** — O bmchat trabalha apenas com mensagens diretas entre identidades e contatos

Por ser retransmissão entre voluntários, **nada é instantâneo**: entre publicar e o outro lado receber passam minutos, e a primeira sincronização pode levar de minutos a horas.

## 3. Prova de trabalho (PoW)

Para impedir spam sem precisar de cadastro, a rede exige **prova de trabalho**: antes de publicar qualquer objeto, seu computador precisa resolver um quebra-cabeça criptográfico.

**Pontos importantes:**
- ⚙️ Dificuldade mínima **1000/1000 por objeto** — regra da rede, não opção do programa
- ⏱️ Custa CPU de verdade: cada objeto leva de dezenas de segundos a alguns minutos
- 📊 O rodapé mostra `PoW: N` enquanto calcula
- 🔄 Fechar o programa cancela o PoW; a mensagem pendente tenta de novo a cada 10 minutos

**Símbolos da conversa:**
| Símbolo | Significado |
|---------|-------------|
| 🕐 | Ainda calculando PoW ou aguardando chave pública |
| ✓✓ cinza | Publicado na rede |
| ✓✓ azul | Entregue (ACK recebido) |

## 4. Instalação e execução

**Requisitos:** Python 3.10+ (testado em 3.14), Tkinter e as dependências.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 run.py
```
Diretório de dados padrão: ~/.bmchat. Para usar outro:

> BMCHAT_DATA=/caminho/para/dados python3 run.py

## 5. Primeiros passos
Na primeira abertura, uma identidade já é criada. Abra o menu ☰ → Minha identidade e copie seu endereço BM-... — é ele que você envia aos contatos

Adicione alguém: botão ✎ → Novo contato, colando o BM-... dele

Abra a conversa e escreva

Nos bastidores: o bmchat publica um pedido da chave pública do contato; quando ela chega (minutos), a mensagem é cifrada e enviada

## 6. Guia de uso
 - **Conversas** — lista à esquerda com prévia, horário e selo de não-lidas; busca pela lupa
 - **Mouse** — botão direito na conversa (Abrir, Copiar endereço, Excluir conversa, Remover contato); botão direito na bolha (copiar texto, mostrar detalhes)
 - **Backup** — mostra chaves privadas em WIF com aviso explícito; permite salvar em arquivo, copiar, importar e exportar/importar keys.dat
 - **Proxy/darknet** — Tor (9050/9150), I2P (SOCKS 4447, HTTP 4444) ou conexão direta
 - **Diagnóstico de red**e — proxy, conexões, tráfego, inventário; botões para copiar relatório e apagar objetos
 - **Ver log** — eventos de rede e mensagens com botão de copiar
 - **Rodapé** — Rede: E/T, Objetos, Pares, PoW, Pendentes e Proxy

## 7. Onde ficam os dados

 - Tudo em `~/.bmchat` (ou $BMCHAT_DATA): 
 - **bmchat.db** (SQLite): identidades, chaves, contatos, mensagens, objetos, configurações
   **knownnodes.dat:** pares conhecidos e reputação

[!CAUTION]
**Faça backup das chaves! Quem tiver acesso a esses arquivos tem sua identidade. O banco não é cifrado.**

## 8. Como funciona por dentro (protocolo)
- **Tipos de objeto** — getpubkey, pubkey (v4), msg (v1, com ack_data), broadcast (v5)
- **Comandos de rede** — version, verack, addr, inv, getdata, object, ping, pong, dinv, error
- **Criptografia** — ECIES (ECDH secp256k1 + AES-256-CBC + HMAC-SHA256) e ECDSA em DER/SHA256
- **Validação** — PoW mínimo, janela de validade, tamanho máximo, assinatura
- **ACK** — remetente embute objeto pronto; destinatário valida e re-anuncia

## 9. Estrutura do código

    bmchat/
      version.py    # versão rolling (git: CalVer + commits + sha)
      crypto/       # ecc, ecies, keys, pow
      protocol/     # const, packets, objects, address
      net/          # proxy, peers, manager, peer
      core/         # database, client (envio, ACK, backup, retry)
      gui/          # app (interface Telegram-like), dialogs
    run.py          # ponto de entrada
    tests/      

# Suporte
**Menu ☰ → Suporte…: canal oficial de suporte, com endereço e botão Conversar agora.**

> Prazos realistas: Resposta pode levar horas ou dias; casos complexos
> podem se estender por semanas PoW mínimo 1000/1000 por objeto é
> inegociável Cada envio custa CPU nos dois lados, mais retransmissão
> P2P Enviar diagnóstico: monta relatório (versão, sistema, rede,
> contas, pendentes, log — sem chaves privadas ou conteúdo) com
> consentimento explícito para envio.

## 10. Testes

    python3 -m pytest tests/ -q

 - Cobrem ciclo de pubkey, envio com ACK, rede local, assinaturas DER,
   PoW, derivação de chans, ECIES, persistência, backup/restore. Testes
   aumentam a confiança, não provam ausência de bugs.

## 11. Limites e riscos conhecidos
[!IMPORTANT]

Este software não é auditado. 
 - **Ao usá-lo, assuma que:** Bugs e vulnerabilidades podem existir,
   incluindo perda de mensagens, corrupção de dados ou execução remota
 - **Privacidade limitada** — tamanho, horário e volume do tráfego são
   visíveis; sem proxy, IP fica exposto
 - **Sem forward secrecy** — chave vazada no futuro permite ler mensagens   
   antigas gravadas Anonimato não é garantido
- **Chaves** — perda = perda permanente da identidade; vazamento = comprometimento total
- **Lentidão** — minutos a horas é normal (PoW + retransmissão)
- **Compatibilidade** — alvo: Bitmessage v3/stream 1 e objetos v1/v4/v5
Relate problemas com Ver log e Diagnóstico de rede.

**Licença: 0BSD (BSD Zero Clause) — a mais permissiva possível.**

## 12. Versionamento
**Rolling release no branch rolling-release: cada commit é uma versão no formato AAAA.MM.DD+r<commits>.g<sha>[.dirty].**

Atualizações via git pull:

**Ao abrir, confere commits novos e avisa com janela
Menu ☰ → Verificar atualizações faz checagem na hora
Executa ``` git pull --ff-only ``` (só avanço direto)
Programa reinicia sozinho na nova versão**

## Solução de problemas
- **Mensagem presa no relógio** — verifique legenda do contato (aguardando chave pública) e PoW: N no rodapé
- **Mensagem não chega** — confira saída do relógio para ✓✓ (publicada) e depois ✓✓ azul (entregue)
- **Rede zerada (Rede: 0/X)** — sem internet, firewall, proxy errado ou DNS indisponível
- **Relógio divergente** — diagnóstico acusa DIVERGENTE; acerte data/hora do sistema
- **Primeira sincronização lenta** — dezenas de milhares de objetos; não use "Apagar objetos"
- **Programa fechou no meio do envio** — PoW cancelado, mas mensagem tenta de novo ao reabrir

**Nada resolveu — copie Ver log e Diagnóstico de rede e envie ao suporte**

## 🔗 Links úteis:

[Repositório no GitHub](https://github.com/krascovictbr/bmchat)

[Relatar issue](https://github.com/krascovictbr/bmchat/issues)

[Licença 0BSD](https://license/)

***Última atualização: Setembro 2026***