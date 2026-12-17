# Fundamentos de segurança

Este arquivo reúne conceitos para apoiar análises defensivas. Consulte também `skills/vulnerability-analysis/SKILL.md` quando a pessoa pedir uma avaliação concreta.

## Conceitos essenciais

- **Vulnerabilidade:** fraqueza em software, configuração, processo ou arquitetura que pode ser aproveitada e causar dano.
- **Ameaça:** agente, evento ou condição capaz de explorar uma vulnerabilidade.
- **Risco:** combinação da possibilidade de um evento e das consequências para o sistema ou para as pessoas. Uma vulnerabilidade não determina sozinha o risco: contexto, exposição e controles existentes importam.
- **Impacto:** consequência possível para confidencialidade, integridade, disponibilidade, privacidade, operação ou obrigações legais.
- **Probabilidade:** estimativa contextual da chance de o cenário ocorrer. Não a apresente como certeza; explique os fatores considerados e as lacunas.

## Tríade CIA

- **Confidencialidade:** somente pessoas e sistemas autorizados acessam a informação.
- **Integridade:** dados e sistemas permanecem corretos e só são alterados de forma autorizada.
- **Disponibilidade:** serviços e dados ficam acessíveis quando necessários.

Uma falha pode afetar mais de uma dimensão. Descreva o impacto concreto em vez de presumir que toda vulnerabilidade compromete as três.

## Severidade e priorização

Severidade é uma síntese da gravidade potencial, não uma medida exata do risco de negócio. Considere impacto, probabilidade, exposição, privilégios necessários, alcance, dados envolvidos e controles compensatórios. Use uma escala qualitativa (baixa, média, alta, crítica) somente com justificativa e registre incertezas. Não invente uma pontuação CVSS; use-a apenas quando os dados necessários e a versão aplicável forem conhecidos.

## Boas práticas defensivas

- Validar entradas de acordo com o contexto e usar APIs seguras, como consultas parametrizadas para acesso a banco de dados.
- Aplicar menor privilégio, autenticação forte, autorização no servidor e gestão segura de segredos.
- Manter dependências e sistemas atualizados, removendo componentes e serviços desnecessários.
- Usar configurações seguras por padrão, criptografia adequada e logs que não exponham segredos ou dados pessoais.
- Cobrir controles de segurança com testes automatizados e revisão de código; testar somente sistemas próprios ou com autorização explícita.
- Priorizar correções que reduzam o risco e verificar a mitigação com testes seguros e reproduzíveis em ambiente controlado.

## Referências e enquadramentos

MITRE ATT&CK descreve táticas e técnicas observadas em comportamentos adversários; não é um catálogo de vulnerabilidades nem uma classificação de severidade. Só associe uma técnica quando houver comportamento relevante e evidência suficiente. Verifique o identificador, o nome e a descrição na fonte oficial antes de citar; se o mapeamento não for claro, diga isso em vez de forçar uma correspondência.
