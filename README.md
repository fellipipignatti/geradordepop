# Med+ | Agente Gerador de POP

> Ferramenta interna da **Med+ Group** para geração automatizada de Procedimentos Operacionais Padrão (POP) a partir de voz, áudio ou texto, com exportação para Word e integração com Miro.

---

## Funcionalidades

- **Gravação de voz** diretamente no browser
- **Upload de áudio** (MP3, WAV, M4A, OGG, OPUS, WEBM — incluindo arquivos do WhatsApp)
- **Inserção de texto** por digitação, colagem ou upload de `.txt` / `.md`
- **Transcrição automática** via Claude API (sem chave extra) ou Whisper API (OpenAI)
- **Geração de POP completo** no padrão `MMS.BR.XX.POP.XXX` com todas as 7 seções obrigatórias
- **Exportação para Word** (.doc) com cabeçalho, tabela de assinaturas e aviso de cópia controlada
- **Payload JSON para o Miro** pronto para criar fluxogramas via API REST

---

## Estrutura do POP gerado

| Seção | Conteúdo |
|-------|----------|
| 1. Objetivo | Finalidade do procedimento |
| 2. Referências | Normas RBAC, ISO, ANAC aplicáveis |
| 3. Termos e Definições | Siglas e conceitos do processo |
| 4. Responsabilidades | Matriz de responsáveis por ação |
| 5. Equipamentos e EPIs | Recursos necessários |
| 6. Etapas do Processo | Passo a passo com responsável por etapa |
| 7. Registros | Formulários vinculados (MMS.BR.XX.FOR.XXX) |

---

## Como usar

### Opção 1 — GitHub Pages (recomendado)

1. Faça fork deste repositório
2. Vá em **Settings → Pages**
3. Em **Branch**, selecione `main` e pasta `/root`
4. Clique em **Save**
5. Acesse a URL gerada: `https://seu-usuario.github.io/agente-pop-medmais/`

### Opção 2 — Uso local

Abra o arquivo `index.html` diretamente no navegador. Não requer servidor.

---

## Configuração das APIs

A ferramenta funciona **sem nenhuma chave** em modo demonstração.

Para ativar a geração real de POP:

### Claude API (transcrição + geração de POP)
A chave Claude é gerenciada pelo ambiente de deploy. Para uso local, o sistema usa o modo demonstração com dados de exemplo.

### Whisper API — OpenAI (opcional)
Para transcrição de maior precisão em áudios longos:
1. Acesse [platform.openai.com](https://platform.openai.com)
2. Gere uma chave de API
3. Insira a chave no campo **"Chave Whisper API"** na etapa 2 da ferramenta

> **Nota de segurança:** Nunca publique sua chave de API no código. Use sempre o campo de input da interface.

---

## Integração com Miro

O sistema gera automaticamente um payload JSON compatível com a [API REST do Miro](https://developers.miro.com/reference/create-shape).

Para criar o fluxograma no Miro:
1. Gere o POP normalmente
2. Na etapa **Exportar**, copie o JSON do Miro
3. Use a URL do seu board: `https://api.miro.com/v2/boards/{board_id}/shapes`
4. Faça POST para cada shape e conector usando sua chave de acesso Miro

---

## Padrão documental Med+ Group

Os POPs gerados seguem o padrão interno da Med+ Group:

- **Código:** `MMS.BR.[ÁREA].POP.[NNN]`
- **Formulários:** `MMS.BR.[ÁREA].FOR.[NNN]`
- **Certificações:** ISO 9001:2015 · ISO 14001:2015 · ISO 45001:2018
- **Área BA:** Bombeiros de Aeródromo (SESCINC)
- **Área GQ:** Qualidade e Processos
- **Área OP:** Operações
- **Área RH:** Recursos Humanos
- **Área TI:** Tecnologia da Informação
- **Área SM:** Serviços Médicos

---

## Tecnologias

- HTML5 / CSS3 / JavaScript (vanilla — sem dependências externas)
- [Claude API](https://docs.anthropic.com) — Anthropic
- [Whisper API](https://platform.openai.com/docs/guides/speech-to-text) — OpenAI (opcional)
- [Miro REST API](https://developers.miro.com) (para integração de fluxogramas)
- Web Audio API (gravação de voz no browser)
- FileReader API (upload e leitura de arquivos)

---

## Roadmap

- [ ] Autenticação corporativa (SSO)
- [ ] Histórico de POPs gerados (localStorage)
- [ ] Integração direta com Miro (sem copiar JSON)
- [ ] Geração de DOCX nativo com python-docx (backend)
- [ ] Suporte a múltiplos idiomas
- [ ] Webhook WhatsApp Business para envio direto de áudio

---

## Licença

Uso interno Med+ Group. Todos os direitos reservados.

---

*Desenvolvido com Claude (Anthropic) — Med+ Quality Agent v2.0*
