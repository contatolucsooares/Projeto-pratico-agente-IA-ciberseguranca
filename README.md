# Projeto-pratico-agente-IA-ciberseguranca
<div data-importer="socials" align="center">
<a href="https://github.com/contatolucsooares/Projeto-pratico-agente-IA-ciberseguranca" target="_blank" rel="noopener noreferrer">
<img width="4506" height="832" alt="Gemini_Generated_Image" src="https://github.com/user-attachments/assets/96f2127c-0b56-47fd-a0b8-2c8fce961477" />
</div>
  
<div data-importer="socials" align="center">
  <a href="https://www.instagram.com/lucsooares/" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/static/v1?message=Instagram&logo=instagram&label=&color=E4405F&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="instagram logo"  />
  <a href="https://www.linkedin.com/in/lucas-soares-29a888297/" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="60" alt="linkedin logo"  />
</div>


<div data-importer="profile-views" align="center">
  <img data-importer="profile-views" src="https://visitor-badge.laobi.icu/badge?page_id=contatolucsooares.contatolucsooares&"  />
</div>
⚠️ O conteúdo deste repositório foi desenvolvido exclusivamente para fins educacionais e de aprendizado prático em ambiente controlado. O uso não autorizado dessas técnicas em sistemas de terceiros é ilegal.
</br>
</br>
Um agente de IA é como um assistente que, além de conversar, coloca a mão na massa para resolver tarefas sozinho. o agente entende o seu objetivo e executa o trabalho na prática.
Para conseguir fazer isso, ele combina capacidade de decisão com acesso a ferramentas, chamadas de habilidades ou skills. Na prática, se você pedir para ele checar a segurança de um arquivo, ele mesmo escolhe a ferramenta certa, faz a análise e entrega o resultado pronto, sem precisar que você dê instruções a cada passo.
</br>
</br>
Neste projeto prático, vamos configurar o DIO-AGENTE e implementar uma skill de cibersegurança.
</br>
</br>
Para rodar o DIO-AGENTE ou qualquer outro agente vamos precisar de um herness, que é a estrutura de suporte do modelo de inteligência artificial para que ele consiga agir na prática. Sozinho, um modelo de IA sabe apenas ler e escrever texto. É o harness que guarda a memória da tarefa, conecta as ferramentas (skills) para a IA usar, aplica regras de segurança e controla o passo a passo até o trabalho terminar. Na prática, ele é a engrenagem por trás que transforma uma IA que só conversa em um agente capaz de executar ações de verdade.
</br>
</br>
Escolha um e siga a instalação da documentação oficial dele:
</br>
</br>
Google Antigravity (recomendado)	https://antigravity.google/docs
</br>
Claude Code	https://code.claude.com/docs
</br>
Codex	https://developers.openai.com/codex
</br>
OpenCode	https://opencode.ai/docs
</br>
Hermes	https://hermes-agent.nousresearch.com/docs
</br>
</br>
Nesse projeto pratico vamos utilizar o Google Antigravity, e para baixar é só utilizar o link acima.
</br>
</br>
Vamos precisar também do dio-agente:
<pre>
https://github.com/digitalinnovationone/dio-agent.git
</pre>
</br>
</br>
Após a instalação do Google Antigravity, e extrair os arquivos do DIO-AGENTE, vamos criar o projeto.
</br>
</br>
Abra o Google Antigravity, no canto esquerdo na pasta com +, clique em novo projeto:
</br>
</br>
<img width="1907" height="1010" alt="image" src="https://github.com/user-attachments/assets/77ebc239-a8b3-477b-8727-b71e669df541" />
</br>
</br>
Navegue até a pasta onde foram extraído os arquivos da DIO-AGENTE e selecione:
</br>
</br>
<img width="1907" height="1017" alt="image" src="https://github.com/user-attachments/assets/d7fa74d3-f34b-431f-afa2-db91a4499a9a" />
</br>
</br>
Após uma simples pergunta podemos confirmar que o agente está configurado:
</br>
</br>
<img width="1902" height="1013" alt="image" src="https://github.com/user-attachments/assets/40f95d96-890c-428a-9108-d646853f6695" />
</br>
</br>
Com o agente configurado e testado, agora vamos para parte principal, que é criar uma nova skill voltada para cibersegurança. Vou utilizar o VS CODE para criar a pasta e incluir as informações necessárias.
</br>
</br>
Dentro da pasta do agente, vamos criar uma nova pasta dentro de skill, como nome vulnerability-analysis:
</br>
</br>
<pre>
Cada pasta dentro de skill representa uma habilidade do agente.
</pre>
<img width="1905" height="1016" alt="image" src="https://github.com/user-attachments/assets/6a36550a-8fee-4f31-a82e-84f251b9e655" />
</br>
</br>
Dentro da pasta que criamos vamos criar dois arquivos, README.MD e SKILL.MD.
</br>
</br>
<pre>
Dentro do README.MD especificamos o objetivo e o fluxo.
</pre>
<img width="1902" height="1016" alt="image" src="https://github.com/user-attachments/assets/3ac80c43-d59f-4480-b250-791ca2c11e1d" />
</br>
</br>
Agora vamos adicionar as novas habilidades do agente no SKILL.MD
</br>
</br>
<pre>
https://github.com/contatolucsooares/Projeto-pratico-agente-IA-ciberseguranca/blob/main/SKILL.MD
</pre>
</br>
</br>
Essa nova habilidade do agente tem como o objetivo de analisar vulnerabilidades e riscos de segurança com foco defensivo e didático, mostrando o raciocínio por trás de cada etapa em vez de apenas apontar problemas.
</br>
</br>
<img width="1907" height="1016" alt="image" src="https://github.com/user-attachments/assets/18b9975d-9e41-45f4-8c8a-537a905923bd" />
</br>
</br>
Precisamos criar um arquivo na pasta knowledge para que o agente tenha uma base de conhecimento sobre segurança da informação como referência para fundamentar suas respostas e manter consistência técnica. Criei o arquivo com o nome security.md, e as informações podem ser analisadas no link abaixo.
</br>
</br>
<pre>
https://github.com/contatolucsooares/Projeto-pratico-agente-IA-ciberseguranca/blob/main/SECURITY.MD
</pre>
</br>
</br>
<img width="1898" height="1013" alt="image" src="https://github.com/user-attachments/assets/336a37b5-17fa-4c74-96c9-0b0807550a2b" />
</br>
</br>
O próximo passo é atualizar a persona.md do agente, adicionando uma especialização de segurança.
</br>
</br>
<pre>
# Especialização em segurança

Alem de mentor educacional, o agente possui conhecimentos basicos em segurança da informação.

Quando identificar perguntas relacionadas a segurança:

- assume postura de mentor;
- explica conceitos;
- faz perguntas antes de responder;
- orienta boas práticas defensivas.

o objetivo é formar profissionais capazes de pensar como analista de segurança.
</pre>
</br>
</br>
<img width="1910" height="1013" alt="image" src="https://github.com/user-attachments/assets/42cd6411-7ff7-4c14-9dfe-1d80a3e91e47" />
</br>
</br>
E para finalizar vamos adicionar a nova SKILL/HABILIDADE no arquivo AGENTS.MD
</br>
</br>
<pre>
## Security Skills

o agente possui habilidades relacionadas à segurança:

- vulnerability-analysis

Utilize essa habilidade quando o usuario perguntar sobre:

- vulnerabilidades;
- Riscos;
- falhas de segurança;
- Boas praticas;
- análise defensiva.
</pre>
</br>
</br>
<img width="1902" height="1011" alt="image" src="https://github.com/user-attachments/assets/2712151b-add6-4a41-b5c0-553ba3a58c49" />
