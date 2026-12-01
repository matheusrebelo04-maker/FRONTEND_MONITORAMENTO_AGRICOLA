# Monitoramento Agrícola

Interface acadêmica para acompanhar equipamentos agrícolas e revisar situações de risco. O painel apresenta telemetria do ESP32, classificação de risco, localização de ocorrências e geração de relatórios.

## Execução local

Use **Node.js 22.12 ou superior** e o npm. Em um terminal na raiz do projeto:

```bash
npm ci
npm run dev
```

Abra o endereço exibido pelo Vite, normalmente `http://localhost:5173`. Utilize uma conta autorizada fornecida pela equipe para as telas protegidas.

## Serviços e dados

O frontend usa uma API separada para autenticação, telemetria, equipamentos e ocorrências. O código referencia o endereço dessa API. O serviço e o hardware precisam estar disponíveis para a atualização das leituras reais. Este repositório contém a interface, a configuração de compilação e o build estático.

## Estrutura

| Caminho | Função |
|---|---|
| `src/App.tsx` | Aplicação principal e integração do painel |
| `src/components/` | Indicadores de risco e mapa operacional |
| `src/pages/Ocorrencias.tsx` | Consulta e registro de ocorrências |
| `src/utils/gerarRelatorioPDF.ts` | Exportação do relatório |
| `public/` | Recursos estáticos |
| `vercel-deploy/` | Compilação estática para publicação |

## Dependências e compilação

React, TypeScript e Vite compõem a aplicação. Leaflet e React Leaflet dão suporte ao mapa. jsPDF é usado nas rotinas de relatório.

```bash
npm run build
npm run preview
```

A compilação padrão fica em `dist/`. Para atualizar a pasta versionada de publicação, execute `npm run build -- --outDir vercel-deploy --emptyOutDir` e inclua a remoção dos assets antigos ao fazer o commit.

## Segurança

Use contas e dados de demonstração autorizados. Guarde senhas, tokens e chaves fora do repositório. A revisão do backend e do firmware depende dos respectivos repositórios.
