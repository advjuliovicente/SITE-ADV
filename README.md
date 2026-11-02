# Site Vicente Advocacia

Site institucional do escritório. São três páginas em HTML puro, sem framework,
sem build e sem banco de dados: cada arquivo é autossuficiente e abre sozinho.

## Estrutura

```
index.html        página principal (advocacia e as especializações)
voo/index.html    direito do passageiro aéreo
contas/index.html recuperação de contas digitais
```

No ar, os endereços ficam assim:

| Página | Endereço |
|---|---|
| Principal | `/` |
| Passageiro aéreo | `/voo` |
| Contas digitais | `/contas` |

## Como alterar os dados de contato

Em cada arquivo, no início do `<script>` no final da página, existe um bloco
`CONFIG` (na principal) ou a constante `WHATS` (nas especializadas) com o
WhatsApp e o e-mail. É só trocar o valor e salvar.

Os números ficam no formato internacional, só dígitos: `55` + DDD + número.

## Imagens nos quadros da página de contas

Os quatro quadros ao redor do cadeado, no topo de `/contas`, aceitam imagens
próprias. Basta colocar na pasta `contas/` os arquivos `app-1.png`, `app-2.png`,
`app-3.png` e `app-4.png`, quadrados, com fundo transparente, por volta de
200x200. Cada arquivo que existir substitui o ícone daquele quadro. Sem os
arquivos, os ícones desenhados continuam aparecendo.

## Publicação

Qualquer hospedagem de arquivos estáticos serve. No Vercel, o projeto é
detectado como site estático: sem comando de build e sem pasta de saída.

## Observações

As fontes vêm do Google Fonts. Se não carregarem, o site continua legível,
apenas com a tipografia padrão do navegador.

O conteúdo segue o Provimento nº 205/2021 do Conselho Federal da OAB: é
informativo, não constitui oferta de serviços nem promessa de resultado.
