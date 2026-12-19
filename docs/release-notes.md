Correções de conjuração de NPCs e documentação de importação na v1.0.18:

- **`Forma Etérea` (Rosavalda 'Rose' Durst e Thornboldt 'Thorn' Durst):** alterada de `method: "spell"` (`spellSlot: true`) para `method: "innate"` (`spellSlot: false`) tanto em `cosrl-arca-actors` quanto em `cosrl-arca-adventure`, eliminando o aviso de ausência de espaços de magia ao conjurar.
- **Guia de importação (`README.md`):** adicionado aviso para importar o arco apenas pelo compêndio de Aventura mantendo os IDs dos documentos, evitando pastas duplicadas e tokens com referência quebrada.
- **Higiene do repositório:** adicionado `.env` ao `.gitignore`.
- **Validação:** `npm test` executado com sucesso e varredura automatizada confirmou `0` ocorrências nos compêndios.

**Cenas/atores já importados no mundo:** atualizar o módulo não altera automaticamente documentos já importados. Em mundos existentes, ajuste manualmente `Forma Etérea` em Rose e Thorn para Magia Inata (sem consumir espaço).
