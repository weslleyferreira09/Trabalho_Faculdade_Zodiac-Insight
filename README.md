# Zodiac Insight

WESLLEY DO VALE FERREIRA

PORTIFÓLIO–RELATÓRIO AULA PRÁTICA:
Programação Web

Relatório de Aula Prática: Programação Web

Prof. Renan Cleverson Laureano Flor da Rosa

          Atividade proposta:

Criar uma página frontend com um formulário contendo um campo para inserção da data de nascimento e um botão para realizar consulta de signo
Desenvolver uma página frontend que contenha o resultado da consulta ao signo zodiacal;
Desenvolver a lógica necessária para realizar a consulta a um arquivo XML que contenha as informações de cada signo;
Desenvolver a estilização das páginas: formulário e resultado.
Testar a aplicação.

    PIAUI 2026

Relatório de Aula Prática: Programação Web

Disciplina: Programação Web

Atividade: Unidade 4 - Seção 4.3

Projeto: Zodiac Insight

Este relatório detalha o desenvolvimento da aplicação web Zodiac Insight, uma plataforma dinâmica e interativa concebida para fornecer análises astrológicas precisas a partir da data de nascimento do usuário.

O projeto destaca-se pela sua interface sofisticada, utilizando o conceito de Glassmorphism (efeito de vidro) com uma paleta de cores Ouro Estelar, focada na experiência do usuário (UX) e no impacto visual. A solução integra tecnologias front-end modernas com processamento back-end em PHP, utilizando um arquivo XML como base de dados estruturada para as informações dos signos.

Esta arquitetura garante uma aplicação leve e de alta performance, otimizando o acesso aos dados astrológicos sem a necessidade de um banco de dados relacional complexo, mantendo a integridade e a facilidade de manutenção do sistema.

Objetivos Alcançados
Interface de Entrada: Desenvolvimento de um formulário responsivo e intuitivo para a inserção da data de nascimento, utilizando validações nativas de HTML5 e uma estética de luxo.

Exibição de Resultados: Criação de uma página de destino dinâmica que apresenta o signo, descrição personalizada e características essenciais com tipografia refinada.

Persistência e Leitura de Dados (XML): Estruturação e consumo de um arquivo signos.xml contendo os períodos (dia/mês) e metadados de cada um dos 12 signos, otimizando a recuperação de informações.

Estilização e UX Premium: Implementação do conceito Ouro Estelar utilizando Bootstrap 5 e CSS3, com foco em um design "Dark/Mystic" e uso avançado de Glassmorphism.

Lógica de Datas: Implementação de algoritmos de comparação cronológica para garantir a precisão dos resultados, incluindo o tratamento de signos que cruzam o ano civil.

Metodologia e Infraestrutura
Para a execução e teste do projeto, foram utilizadas as seguintes ferramentas:

Editor de Código: Visual Studio Code (VS Code).

Servidor Local: XAMPP (Apache para processamento PHP).

Linguagens: PHP 8.x, HTML5, CSS3.

Framework Visual: Bootstrap 5.2.0.

Formato de Dados: XML (Extensible Markup Language).

Desenvolvimento do Projeto / Estrutura de Arquivos
O projeto foi organizado de forma modular para facilitar a manutenção:

index.php: Portal principal com o formulário de consulta sob o tema Zodiac Insight.

show_zodiac_sign.php: Script de back-end para processamento da lógica de negócio e renderização do resultado.

signos.xml: Base de dados estruturada com as tags <signo>, <dataInicio>, <dataFim> e descritivos.

style.css: Folha de estilo personalizada contendo a identidade visual Ouro Estelar.

Lógica de Programação e Integração XML
A integração foi realizada através da função simplexml_load_file do PHP.

Solução Técnica: As datas foram tratadas como objetos da classe DateTime, permitindo a comparação precisa no formato m-d.

Tratamento de Exceção (Capricórnio): Foi implementada uma condicional específica para períodos que iniciam em dezembro e terminam em janeiro, assegurando que o sistema identifique corretamente o signo na virada do ciclo anual.

Design e Interface (UX/UI)
A aplicação adotou uma estética mística de alto padrão:

Glassmorphism: Cards com fundo semitransparente em tons escuros e efeito de desfoque (backdrop-filter).

Paleta de Cores: Uso de gradientes radiais em preto profundo com detalhes em Ouro Metálico (#d4af37) e Dourado Claro (#f1d592).

Tipografia: Foco em legibilidade e espaçamento (tracking-widest) para reforçar a autoridade do "Insight" astrológico.

Resultados e Testes
Teste de Integridade: Validação de datas críticas (ex: 20/01 e 21/12) para garantir que todos os 12 signos sejam retornados corretamente.

Responsividade: A interface manteve a elegância visual tanto em desktops quanto em dispositivos móveis, adaptando o grid do Bootstrap.

Validação de Dados: O sistema impede o envio de campos vazios ou formatos inválidos via atributos de segurança do formulário.

Conclusão
A atividade prática cumpriu integralmente todos os requisitos propostos. A experiência demonstrou a viabilidade do PHP na manipulação de dados estruturados em XML e a importância de um front-end impactante para a retenção do usuário. O sistema Zodiac Insight consolida-se como uma aplicação robusta, funcional e com estética superior, unindo perfeitamente o processamento de dados back-end com uma interface moderna e envolvente.
