# Zona Infectada

Jogo mobile de tiro visto de cima, em pixel art, contra waves de zumbis.

**Jogar:** https://josueledo.github.io/zona-infectada/

- 15 fases com estrelas e modo infinito
- Loja com colete, melhorias e armas
- Tiro automático em quem entra no círculo, ou mira manual com o polegar direito
- Caixas com armas, munição e kits de vida

## Rodar no computador

```
python3 -m http.server 8000
```

Abra http://localhost:8000. WASD para andar, segure o mouse para mirar.

Tudo está em `index.html`; os personagens estão em `sprites.webp`. Armas, zumbis e preços ficam nas tabelas `W`, `Z`, `PRICE` e `GEAR`.
