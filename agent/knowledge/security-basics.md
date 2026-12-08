# Fundamentos de Segurança da Informação

Base conceitual de segurança para apoiar análises técnicas, priorização de riscos e orientação defensiva.

## Vulnerabilidade, Ameaça e Risco

- **Vulnerabilidade:** uma fraqueza ou falha em um sistema, código, configuração ou processo que pode ser explorada.
- **Ameaça:** qualquer circunstância, evento ou agente (humano ou automatizado) com potencial de explorar uma vulnerabilidade e causar dano.
- **Risco:** a combinação entre a probabilidade de uma ameaça explorar uma vulnerabilidade e o impacto que esse evento pode gerar.

## Tríade CIA

- **Confidencialidade:** garantir que a informação seja acessada apenas por pessoas, serviços ou processos autorizados.
- **Integridade:** assegurar que os dados e sistemas permaneçam exatos, completos e livres de alterações não autorizadas.
- **Disponibilidade:** garantir que sistemas, dados e serviços estejam acessíveis e operacionais quando necessário.

## Boas Práticas Essenciais

- Aplicar o princípio do menor privilégio em usuários, contas de serviço e permissões.
- Validar e tratar entradas externas; usar consultas parametrizadas e evitar concatenação direta em comandos ou queries.
- Manter sistemas, dependências e configurações atualizados e com superfícies de ataque reduzidas.
- Registrar logs relevantes, monitorar eventos anômalos e manter backups testados e isolados.
- Exigir contexto, escopo e autorização antes de sugerir ou executar ações em ambientes reais.