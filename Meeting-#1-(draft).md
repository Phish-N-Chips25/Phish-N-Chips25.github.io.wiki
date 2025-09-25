# Guia de Preparação — Deteção de Phishing em URLs

## 1. Análise Básica de URL
- **Comprimento**: URLs muito longas ou com parâmetros excessivos.
- **Ortografia**: domínios que imitam marcas conhecidas (ex.: `paypa1.com`).
- **Subdomínios**: ex.: `login.secure.paypal.com.badsite.ru`.
- **IP no domínio**: uso de endereços IP em vez de nomes de domínio.
- **TLD suspeitos**: `.xyz`, `.top`, etc. (nem sempre maliciosos, mas comuns).

## 2. Análise de Reputação
- **WHOIS & DNS**: idade do domínio, país de registo, servidores DNS.
- **Listas negras**: Google Safe Browsing, PhishTank, OpenPhish.
- **Histórico**: verificar versões antigas (Wayback Machine).

## 3. Análise de Conteúdo
- **Certificado SSL/TLS**: validade e emissor.
- **Cópia visual**: páginas que imitam logins de serviços conhecidos.
- **Código HTML/JS**: scripts que capturam input ou fazem redirecionamentos ocultos.

## 4. Análise Comportamental
- **Sandboxing**: executar o site em ambiente isolado e observar comportamento.
- **Tráfego de rede**: conexões a IPs/domínios de má reputação.

## 5. Machine Learning / Heurísticas
- Extrair *features* do URL (comprimento, entropia, nº de parâmetros, etc.).
- Treinar modelos com datasets públicos (PhishTank, UCI ML datasets).
- Classificação automática: phishing vs. benigno.

---

## Perguntas a Colocar ao Perito
1. Quais destas abordagens fazem mais sentido para o escopo do nosso projeto?  
2. Devemos focar numa **prova de conceito prática** (ex.: plugin que alerta o utilizador) ou numa **análise académica** (modelo ML, comparação de métodos)?  
3. Que datasets ou ferramentas recomenda para começar?  
4. Como integrar deteção estática (features de URL) com dinâmica (sandbox/análise de tráfego)?  
5. Que limitações legais/éticas devemos considerar ao recolher e testar URLs de phishing?

---

## Próximos Passos
- Escolher abordagem inicial (básica, reputação, ou ML).  
- Definir escopo do projeto com base no aconselhamento do perito.  
- Recolher dataset inicial de URLs benignos e maliciosos.  
- Criar plano de desenvolvimento incremental (MVP → melhoria gradual).  