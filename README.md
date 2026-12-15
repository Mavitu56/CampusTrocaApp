# Campus Troca — Aplicativo Mobile

MVP mobile em **Flutter** do **Campus Troca**, um marketplace C2C restrito à comunidade acadêmica para compra, venda, troca e doação de móveis, eletrodomésticos, livros e itens de uso pontual com foco em segurança (rede fechada via e-mail institucional) e economia circular.

> Repositório complementar da landing page: [CampusTrocaLP](https://github.com/Mavitu56/CampusTrocaLP)

---

## Funcionalidades do MVP

- **Login Institucional (mockado)**: Acesso restrito a e-mails `@unifei.edu.br`, garantindo barreira de segurança da comunidade acadêmica.
- **Home (Catálogo & Busca)**: Barra de busca, filtros por categoria (Tudo, Móveis, Eletros, Livros) e feed de anúncios com preço, tipo de negociação e curso do vendedor.
- **Detalhes do Item**: Visualização completa do anúncio, local de retirada e atalho direto para o chat com o vendedor.
- **Publicação de Anúncio**: Formulário completo para cadastrar novos itens (venda, troca, doação ou empréstimo) e adicioná-los ao catálogo local.
- **Chat 1:1**: Lista de conversas e tela de negociação direta com miniatura do item fixada no topo.

---

## Stack Tecnológica

- **Flutter** (Dart SDK `^3.13.2`)
- **Material Design 3**
- Dados mockados estaticamente em memória para validação de UI/UX do *core loop* (Publicar → Buscar → Negociar)

---

## Estrutura do Projeto

```text
├── lib/                        # Código-fonte Flutter (telas, widgets e models)
├── android/                    # Configuração Android
├── ios/                        # Configuração iOS
├── pubspec.yaml                # Dependências do projeto
└── gemini-code-1788178722127.md # Especificação de produto do MVP
```

---

## Como Rodar Localmente

```bash
# Instalar dependências
flutter pub get

# Executar no emulador ou dispositivo conectado
flutter run
```
