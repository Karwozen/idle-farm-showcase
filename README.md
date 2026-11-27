# Idle Farm | RPG de expedições no navegador

Idle Farm é um RPG de fantasia inspirado em Tibia, jogável no navegador. A proposta é preparar um personagem, escolher uma expedição e acompanhar a caçada automática. A versão atual é uma demonstração em desenvolvimento.

**Estado do projeto** — Demonstração em desenvolvimento, com acesso ao jogo por convite. Este repositório apresenta a experiência e a arquitetura para quem quer conhecer o projeto.

## Da preparação à volta para a cidade

O jogador escolhe uma classe, prepara o personagem e define onde caçar. Durante a expedição, o servidor executa a caçada automática enquanto o cliente mostra o progresso. Ao voltar à cidade, o jogador pode ajustar a dificuldade e preparar a próxima saída.

## Como se joga

1. Crie uma conta de teste e escolha uma das cinco classes: Druid, Warrior, Mage, Paladin ou Monk.
2. Entre no mundo e siga o tutorial interativo para conhecer a interface.
3. Escolha um local de caça, ajuste a dificuldade e inicie uma expedição. Durante a sessão, acompanhe o progresso e os resultados da caçada.
4. Encerre a expedição para voltar à cidade e preparar a próxima.

## Tecnologias

| Componente | Papel no projeto |
| --- | --- |
| OTClient e WebAssembly | Cliente do jogo executado no navegador |
| C++ e Canary | Base do servidor, responsável pelo mundo e pelas sessões de jogo |
| Lua | Regras de jogo, interface e tutorial |
| HTML, CSS e JavaScript | Telas de acesso e integração com o cliente web |
| Python, Flask e MariaDB | API de contas de teste e persistência |
| WebSocket, Nginx e Docker Compose | Conexão com o jogo e execução dos serviços da demonstração |

O navegador apresenta o mundo e a interface. O servidor mantém o estado do personagem e executa as regras da caçada. A demonstração usa contas e dados separados do ambiente de desenvolvimento.

## Demonstração

O acesso de teste é distribuído por convite. Este repositório reúne a documentação pública do projeto. As tecnologias de terceiros mantêm suas respectivas licenças.
