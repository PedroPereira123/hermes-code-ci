# Hermes Code CI

Infraestrutura de validação manual. A fonte é PedroPereira123/hermes-code no commit 40c2f88e9d3b7fdb0d60d64d1825a09b99f99009. Os workflows conferem o SHA antes da instalação congelada com Node 26.15.1 e pnpm 12.26.0.

Em Actions, execute Hermes baseline com o escopo all para validar Linux ou escolha um job para diagnóstico. Execute Hermes Windows separadamente para os casos específicos de plataforma. Verifique o resultado de cada job, o SHA da fonte e a revisão do workflow. Uma execução parcial não comprova a aprovação global.

O job lint executa pnpm check com as regras Effect. O typecheck repete os diagnósticos de tipos sem o lint. O build verifica os artefatos. Os testes usam o workspace e os testes nativos usam Cargo. Cada job tem runner padrão próprio e limite de 90 minutos.

Somente leitura, sem deploy, sem upload de artefatos e sem credenciais externas. Cache do store pnpm por plataforma, versões e hash do lockfile. Não armazene dados de usuário no cache. Use apenas commits públicos revisados. Para mudar de etapa, revise e atualize os SHAs nos dois workflows e nesta documentação, mantendo as execuções anteriores como histórico.