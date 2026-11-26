# Maurício Oliveira — Desenvolvedor Full Stack Java
### Spring Boot + React · Sistemas para escritórios contábeis · Reforma Tributária (IBS/CBS)

---

## 👨‍💻 Sobre mim
Desenvolvedor Full Stack com foco em **Java (Spring Boot)** e **React**, estudando programação desde 2020 e cursando pós-graduação em **Java com Inteligência Artificial**.  
Atuo profissionalmente prestando suporte a sistemas contábeis e fiscais e desenvolvendo ferramentas de automação interna, o que me conferiu sólido domínio de negócio em **NFC-e/NF-e**, rotinas fiscais e na transição para a **Reforma Tributária (IBS/CBS)**.  
**Aberto a vagas de Desenvolvedor Java pleno (remoto).**

---

## 🚀 Projeto em Destaque: Central Contábil / NotaSync

Plataforma SaaS voltada para a rotina de escritórios de contabilidade em Santa Catarina.

* **Problema que resolve:** Elimina a cobrança manual de notas fiscais junto aos clientes do escritório contábil, capturando automaticamente os XMLs de NFC-e (modelo 65) emitidos e cancelados diretamente do webservice da SEF/SC, além de realizar a conciliação bancária multi-extratos e a conferência de alíquotas da Reforma Tributária.
* **Status:** **Em programa piloto** (inscrições abertas para escritórios de SC).

### Arquitetura Simplificada

```mermaid
flowchart LR
    A["React (Vite + TS)"] -->|REST / JWT| B["API Spring Boot 3"]
    B --> C[("PostgreSQL / Flyway")]
    B -->|AES-256-GCM| D["Cofre de Certificados A1"]
    B -->|Conferência IBS/CBS| E["Calculadora Pública RTC"]
    B -->|Sincronização Noturna| F["SEF/SC (NFC-e)"]
```

### Principais Decisões Técnicas
1. **Cofre Criptografado (AES-256-GCM):** Armazenamento seguro de certificados digitais A1 dos clientes e contadores com criptografia autenticada em repouso.
2. **Multi-Tenant com Isolamento por `escritorio_id`:** Separação lógica estrita dos dados e permissões entre escritórios e empresas da carteira.
3. **Versionamento com Flyway:** Evolução rastreável e reproduzível do esquema do PostgreSQL através de migrations versionadas.
4. **Fila de Auditoria com Idempotência:** Prevenção de duplicidade na importação de notas fiscais e conciliação de lançamentos contábeis.
5. **Rotinas Noturnas com Cron Autenticado:** Sincronização programada (02:00) com segredo compartilhado para consultar notas sem sobrecarregar a infraestrutura local do escritório.

🔗 **Links:** [Website Oficial (MakerPixel)](https://www.makerpixeltech.com.br) • [Demonstração da Central](https://mauricio-g-oliveira.github.io/makerpixel-central-contabil/) • [Repositório](https://github.com/Mauricio-G-Oliveira/makerpixel-central-contabil)

---

## 📂 Outros Projetos

* **[StageFlow](https://github.com/Mauricio-G-Oliveira/stageflow):** Plataforma web para gestão de bandas (shows, cachês, contratos e repertório) com React + TypeScript e Spring Boot 3 + PostgreSQL.  
  *Status:* Em uso pela minha banda; versão comercial prevista para 2027.
* **[fintech-core-ledger](https://github.com/Mauricio-G-Oliveira/fintech-core-ledger):** Projeto de estudo de um livro-razão financeiro por partidas dobradas com concorrência determinística (`SELECT FOR UPDATE`) para evitar deadlocks e interceptor de idempotência (UUIDv7).  
  *Status:* Projeto de estudo com simulador live.
* **[makerpixelsite](https://github.com/Mauricio-G-Oliveira/makerpixelsite):** Site estático institucional da MakerPixel Techsystem, com informações dos módulos e canal direto de atendimento.  
  *Status:* Em produção.
* **[banda-livert](https://github.com/Mauricio-G-Oliveira/banda-livert):** Site institucional e press kit digital para contratantes de shows da Banda Livert.  
  *Status:* Em produção.

---

## 🛠️ Stack Tecnológica

* **Back-End:** Java 21, Spring Boot 3, Spring Security, Spring Data JPA, JWT, Flyway, Maven
* **Front-End:** React, TypeScript, Vite, Tailwind CSS, HTML5, CSS3, JavaScript (ES6+)
* **Banco de Dados & Infra:** PostgreSQL, Docker, Git, GitHub Flow, Linux
* **Estudando:** Padrões avançados de microsserviços e mensageria assíncrona (RabbitMQ/Kafka)

---

## 💡 Como eu trabalho

> *"Uso IA para acelerar o desenvolvimento, reviso e compreendo cada parte do código; pratico escrever código do zero diariamente (Java, React e SQL)."*

---

## 📬 Contato

* **LinkedIn:** [linkedin.com/in/mauriciogoulartdev](https://www.linkedin.com/in/mauriciogoulartdev)
* **E-mail:** [mauriciogoulart.deoliveira37@gmail.com](mailto:mauriciogoulart.deoliveira37@gmail.com)
* **WhatsApp:** [(48) 98457-0272](https://wa.me/5548984570272)
* **Localização:** Tubarão, Santa Catarina — Brasil
