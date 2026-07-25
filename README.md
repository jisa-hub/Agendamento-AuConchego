# AuConchego Banho e Tosa - Sistema de Agendamento

Sistema inteligente de agendamento para serviços de banho e tosa de cachorros e gatos.

## 🚀 Como Iniciar

### Pré-requisitos
- Node.js (versão 18 ou superior)
- npm ou yarn

### Instalação

1. Clone o repositório ou navegue até o diretório do projeto

2. Instale as dependências:
```bash
npm install
```

3. Execute o servidor de desenvolvimento:
```bash
npm run dev
```

4. Abra [http://localhost:3000](http://localhost:3000) no seu navegador

## 📱 Funcionalidades

- **Agendamento Online**: Sistema completo de agendamento para banho e tosa
- **Serviços Disponíveis**:
  - Banho
  - Banho e Tosa
  - Tosa Higiênica
  - Tosa da Raça
  - Tosa 0
- **Questionário Personalizado**: Perguntas específicas para cada tipo de serviço
- **Integração WhatsApp**: Envio automático de confirmação via WhatsApp
- **Consulta de Agendamentos**: Verifique seus agendamentos pelo telefone
- **Interface Responsiva**: Funciona em desktop e mobile

## 🎨 Tecnologias Utilizadas

- **Next.js 14**: Framework React
- **TypeScript**: Tipagem estática
- **Tailwind CSS**: Estilização
- **Framer Motion**: Animações
- **Lucide React**: Ícones

## 📝 Configuração

Para configurar o número de WhatsApp, crie um arquivo `.env.local` na raiz do projeto:

```env
NEXT_PUBLIC_WHATSAPP_NUMBER=5587981310564
```

## 🏗️ Estrutura do Projeto

```
src/
├── app/
│   ├── confirmacao/        # Página de confirmação do agendamento
│   ├── consultar-agendamento/  # Consulta de agendamentos existentes
│   ├── horarios/           # Seleção de data e horário
│   ├── questionario/       # Questionário específico do serviço
│   ├── registro/           # Cadastro de tutor e pet
│   ├── layout.tsx          # Layout principal
│   ├── page.tsx            # Página inicial
│   └── globals.css         # Estilos globais
├── lib/
│   └── whatsapp.ts         # Funções de integração WhatsApp
└── types/
    └── index.ts            # Definições de tipos TypeScript
```

## 🐾 Serviços Oferecidos

O sistema oferece 5 tipos de serviços de banho e tosa:

1. **Banho**: Limpeza completa do pet
2. **Banho e Tosa**: Serviço completo de higiene e estética
3. **Tosa Higiênica**: Limpeza das áreas sensíveis
4. **Tosa da Raça**: Tosa seguindo o padrão da raça
5. **Tosa 0**: Tosa completa com máquina zero

Cada serviço tem duração diferente baseada no porte do animal (pequeno, médio ou grande).

## 📞 Suporte

Para suporte ou dúvidas, entre em contato através do WhatsApp configurado no sistema.

---

Desenvolvido com ❤️ para AuConchego Banho e Tosa
