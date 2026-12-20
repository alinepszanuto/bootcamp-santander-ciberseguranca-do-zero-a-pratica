# Uso da ferramenta Medusa do Kali Linux para simulação de ataques em ambientes controlados

## 1. Descrição do projeto

Este projeto tem como finalidade utilizar a ferramenta **Medusa**, disponível no Kali Linux, para simular ataques em ambientes controlados, exclusivamente para fins didáticos.

Para contextualizar a simulação, foi considerada a estrutura organizacional fictícia de uma empresa do setor petrolífero. Nesse cenário hipotético, o servidor da empresa seria o ativo utilizado no estudo dos riscos relacionados ao acesso não autorizado a informações corporativas, como:

1. **Fluxo de caixa:** registro das entradas e saídas de dinheiro.
2. **Demonstrativo de resultados:** informações sobre receitas, custos, despesas e resultados da empresa.
3. **Contratos financeiros:** documentos relacionados a compromissos e operações financeiras.
4. **Relatório da administração:** documento que apresenta informações sobre gestão e desempenho semestral ou anual da empresa.

Essas informações podem influenciar a percepção dos investidores e o comportamento das ações no mercado financeiro. Por isso, o projeto utiliza esse contexto para demonstrar os riscos associados à exposição antecipada de informações financeiras confidenciais ou ainda não divulgadas.

O cenário hipotético considera como motivação de um agente malicioso a obtenção antecipada de informações privilegiadas. O projeto, porém, limita-se à simulação técnica em laboratório, sem acesso a sistemas ou dados reais.

Como o objetivo principal é estudar ataques em ambientes controlados, foram criados usuários fictícios com senhas propositalmente fracas para observar como a ferramenta Medusa se comporta diante de credenciais vulneráveis.

Os usuários e as respectivas senhas fictícias são:

| Usuário | Senha de laboratório |
|---|---|
| `assistenteadm` | `123` |
| `presidenteadm` | `123456` |
| `assistentefinanc` | `1234` |
| `presidfinanc` | `senha123` |
| `conselheiro` | `senha1` |
| `assistenteconselho` | `senha` |

A ferramenta **Medusa**, do Kali Linux, foi utilizada em conjunto com os ambientes vulneráveis **Metasploitable 2** e **DVWA** para estudar, em laboratório, os seguintes cenários:

- Simulação de tentativas de autenticação em FTP.
- Automação de tentativas em formulário web (DVWA).
- Simulação de password spraying em SMB.
- Enumeração de usuários.

## 2. Objetivos do projeto

O projeto foi dividido em três objetivos principais.

### 2.1. Configurar o ambiente

Configurar duas máquinas virtuais (*Virtual Machines – VMs*) no VirtualBox:

- Kali Linux.
- Metasploitable 2.

A comunicação entre as máquinas será realizada por meio de uma rede isolada (*Host-only*), mantendo os testes restritos ao laboratório.

### 2.2. Executar ataques simulados

Realizar, exclusivamente no ambiente controlado, simulações de:

- Tentativas de autenticação em FTP.
- Automação de tentativas em formulário web (DVWA).
- Password spraying em SMB.
- Enumeração de usuários.

### 2.3. Documentar os testes

Registrar os procedimentos e resultados obtidos durante as simulações, incluindo:

- Wordlists simples utilizadas nos testes.
- Comandos utilizados.
- Validação dos resultados de autenticação.
- Recomendações de mitigação.

## 3. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| **Kali Linux** | Sistema operacional utilizado no laboratório de segurança. |
| **Medusa** | Ferramenta utilizada para simular testes de autenticação. |
| **Metasploitable 2** | Ambiente propositalmente vulnerável utilizado nos testes. |
| **VirtualBox** | Software utilizado para criar e gerenciar as máquinas virtuais. |
| **DVWA** | Aplicação web vulnerável utilizada para estudar testes de autenticação. |

## 4. Escopo e segurança

Todas as atividades devem ser realizadas exclusivamente em máquinas virtuais próprias, redes isoladas e sistemas para os quais exista autorização explícita.

Os usuários e as senhas apresentados neste documento são fictícios e destinados somente ao laboratório. Não devem ser reutilizados em contas ou sistemas reais.

O projeto não prevê acesso a servidores corporativos, obtenção de informações confidenciais reais ou realização de testes contra terceiros.

## 5. Resultados esperados

Ao final do projeto, espera-se:

- Compreender o funcionamento básico da ferramenta Medusa.
- Identificar os riscos associados ao uso de senhas fracas.
- Conhecer cenários de vulnerabilidade em mecanismos de autenticação.
- Desenvolver habilidades práticas em segurança da informação utilizando um laboratório controlado.
- Reconhecer medidas de mitigação, como políticas de senhas fortes, limitação de tentativas de autenticação, monitoramento de acessos e autenticação multifator.

---

**Projeto desenvolvido para fins didáticos e de estudo em segurança da informação.**
