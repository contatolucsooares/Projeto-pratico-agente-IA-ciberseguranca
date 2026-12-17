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
</br>
</br>
Finalizando a configuração podemos fazer uma pergunta simples para verificar como agente vai se comportar.
</br>
</br>
<img width="1903" height="1012" alt="image" src="https://github.com/user-attachments/assets/19fae517-b917-44ba-bf98-dc594659b9ee" />
</br>
</br>
Agora vamos pedir para que o agente identifique vulnerabilidades no código abaixo.
</br>
</br>
<img width="1907" height="1011" alt="image" src="https://github.com/user-attachments/assets/90293645-98c2-4fb5-a9da-c227104670d7" />
</br>
</br>
Tivemos o seguinte resultado:
</br>
</br>
<pre>
 1. Vulnerabilidades identificadas e análise de risco
A. Injeção de SQL (SQL Injection) — Severidade: Crítica
Onde: linhas 7–9 de app.py (query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'" seguido de cursor.execute(query)).
O que é e por que acontece: SQL Injection acontece quando dados digitados pelo usuário são colados diretamente dentro de um comando SQL (aqui via f-string). Como não há separação entre comando e dado, caracteres especiais na entrada podem alterar a lógica da consulta enviada ao banco.
Princípios e risco (STRIDE): Afeta Confidencialidade, Integridade e Controle de Acesso (Spoofing e Elevation of Privilege).
Impacto e Probabilidade: Probabilidade alta (basta o campo receber entrada sem validação) e impacto crítico, pois permite burlar a autenticação e acessar a conta de qualquer usuário sem saber a senha.
B. Comparação e provável armazenamento de senha em texto claro — Severidade: Alta
Onde: linha 7 de app.py (AND password = '{senha}').
O que é e por que acontece: A consulta busca no banco comparando a senha exata digitada pelo usuário. Isso indica que a coluna password provavelmente guarda as senhas em texto claro (sem criptografia de mão única).
Princípios e risco (STRIDE): Afeta a Confidencialidade (Information Disclosure e Spoofing).
Impacto e Probabilidade: Probabilidade média (depende do vazamento ou leitura indevida do arquivo banco_de_dados.db) e impacto alto, porque todas as senhas ficam expostas de imediato caso alguém tenha acesso ao banco.
C. Fechamento de conexão não garantido e SELECT * — Severidade: Baixa
Onde: linhas 4–11 de app.py.
O que é e por que acontece: Se ocorrer qualquer erro entre sqlite3.connect e conexao.close() (por exemplo, tabela inexistente ou banco ocupado), conexao.close() não é executado, deixando a conexão aberta. Além disso, SELECT * traz todas as colunas da tabela sem necessidade (o ideal é seguir o princípio do menor privilégio e buscar só o necessário).
Impacto e Probabilidade: Probabilidade média em cenários de erro e impacto baixo (pode causar travamentos no SQLite em acessos simultâneos ou exposição desnecessária de dados em memória).
2. Como um profissional de segurança investiga

Em uma revisão defensiva de código, você normalmente segue três passos:

Rastrear da entrada ao ponto crítico (source-to-sink): Verificar de onde vêm usuario e senha e onde eles são usados (cursor.execute). Tudo que entra sem tratamento e toca o banco ou o sistema operacional é sinal de alerta.
Inspecionar a camada de dados: Conferir como a tabela usuarios foi criada e se as senhas usam hash seguro com salt (um valor aleatório único adicionado a cada senha antes do cálculo do hash, para evitar que senhas iguais gerem códigos iguais).
Checar proteção ao redor do login: Avaliar se quem chama fazer_login aplica limite de tentativas (rate limiting) para dificultar ataques de força bruta e registra falhas em logs (sem nunca gravar a senha nos logs).
3. Código corrigido e melhorias aplicadas

Para corrigir tudo usando apenas a biblioteca padrão do Python (sem precisar instalar pacotes externos), podemos usar:

Consultas parametrizadas (?): O driver do sqlite3 passa os valores separados da instrução SQL, anulando o SQL Injection.
Hash seguro com hashlib.scrypt + hmac.compare_digest: Armazena e verifica apenas um resumo criptográfico seguro com salt (em projetos maiores, bibliotecas dedicadas como argon2-cffi ou bcrypt também são excelentes opções).
try ... finally: Garante que conexao.close() sempre rode, mesmo se houver erro no meio do caminho. (Observação: no sqlite3 do Python, with sqlite3.connect(...) controla apenas transações, não fecha a conexão sozinho).
Validação simples de entrada: Rejeita entradas vazias ou que não sejam texto antes mesmo de ir ao banco.
python
import hashlib
import hmac
import os
import sqlite3
def gerar_hash_senha(senha: str) -> str:
    """Use esta função ao cadastrar o usuário para salvar no banco."""
    salt = os.urandom(16)
    hash_bytes = hashlib.scrypt(
        senha.encode("utf-8"),
        salt=salt,
        n=16384,
        r=8,
        p=1,
    )
    return f"{salt.hex()}:{hash_bytes.hex()}"
def verificar_senha(senha_digitada: str, hash_armazenado: str) -> bool:
    """Compara a senha digitada com o hash salvo no formato 'salt:hash'."""
    try:
        salt_hex, hash_hex = hash_armazenado.split(":", 1)
        salt = bytes.fromhex(salt_hex)
        hash_esperado = bytes.fromhex(hash_hex)
    except ValueError:
        return False
    hash_calculado = hashlib.scrypt(
        senha_digitada.encode("utf-8"),
        salt=salt,
        n=16384,
        r=8,
        p=1,
    )
    # compare_digest evita ataques de temporização (timing attacks)
    return hmac.compare_digest(hash_calculado, hash_esperado)
def fazer_login(usuario: str, senha: str) -> str:
    if not isinstance(usuario, str) or not isinstance(senha, str):
        return "Acesso Negado!"
    if not usuario.strip() or not senha:
        return "Acesso Negado!"
    conexao = sqlite3.connect("banco_de_dados.db")
    try:
        cursor = conexao.cursor()
        # Busca apenas o necessário e usa placeholder (?) contra SQL Injection
        cursor.execute(
            "SELECT password FROM usuarios WHERE username = ?",
            (usuario,),
        )
        resultado = cursor.fetchone()
    finally:
        conexao.close()
    if resultado and verificar_senha(senha, resultado[0]):
        return "Acesso Permitido!"
    return "Acesso Negado!"

Atenção: Repare que fazer_login continua retornando a mesma mensagem genérica "Acesso Negado!" tanto quando o usuário não existe quanto quando a senha está errada — isso é uma boa prática, pois evita revelar a um invasor quais nomes de usuário existem no sistema.

Se quiser aprofundar esses conceitos na prática, vale procurar na plataforma da DIO por um Curso ou Formação voltada para Segurança da Informação / Cibersegurança ou Python com Banco de Dados para praticar autenticação segura em projetos completos.

Para fecharmos o contexto e eu saber se você quer que eu aplique essa correção direto no seu arquivo: esse código faz parte de um exercício de estudo (em que podemos recriar o banco usando gerar_hash_senha) ou já existe um banco_de_dados.db pronto com senhas salvas em texto claro? 
</pre>
