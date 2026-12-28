# SMKVANTH

Firmware de teste para o controlador **M-VAVE SMK-37 PRO**, da VANTH. Identidade visual própria e o recurso **Ataque e Eco**.

> **Ainda não foi testado em um teclado de verdade.** Compila e roda no simulador. Gravar firmware altera o aparelho:
> faça um backup antes e use por sua conta e risco. Projeto sem ligação com a M-VAVE.

## Ataque e Eco
Cada nota do timbre (o ataque) ganha um eco sintetizado que entra logo depois e fica soando.

- **GLOBE**, seta direita duas vezes: **K1** escolhe o eco, **K2** a Metamorfose (mistura), **K3** a duração.
- Com o eco ligado, a **roda MOD** controla a Metamorfose.
- Ecos: Vision, Awareness, Nature, Temperance, Honor, Vidro e Abismo.

## Compilar
O GitHub Actions compila o que está em `smkvanth-fw-fontes.zip` (aba **Actions**) e entrega o artefato `smkvanth-smk37`.

## Créditos e licença
Baseado no [Stage 37](https://github.com/williamteclado/stage37) 1.2.2, de William Teclado, software livre sob a
GNU GPL versão 3 (`GPL-3.0-only`). As modificações do SMKVANTH (2026, William Velásquez / VANTH, com assistência do
Claude) seguem a mesma licença. Os autores de cada parte (motores de som, plataforma `base/`, amostras, fontes de letra)
estão em `CREDITS.md`, dentro do ZIP. O nome e a marca VANTH / SMKVANTH não são licenciados junto com o código.
