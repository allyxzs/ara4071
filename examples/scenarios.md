# ARA 4071 · Organizer — Example scenarios

Worked examples for the Organizer role. Recreate any of them in `index.html` or model them with the Crystal core in `src/ara4071.cr`.

## 1. Garden party logistics (EN)

- **Guests:** 32 invited, 26 confirmed, 3 vegetarian, 1 nut allergy.
- **Vendors:** caterer (deposit paid), string quartet (balance due), rental company (chairs and glassware).
- **Supplies:** 40 chairs, 8 tables, 60 glasses, 2 ice tubs, extension leads.
- **Reminders:** confirm final headcount Monday, pay quartet Friday, collect rentals Saturday 9:00.

## 2. Chá de bebê temático (PT)

- **Convidados:** 28 convidados, 22 confirmados, 5 crianças.
- **Fornecedores:** confeiteira (sinal pago), decoradora (saldo na entrega), fotógrafa.
- **Materiais:** 30 cadeiras, lembrancinhas, balões, caixa de som, gelo.
- **Lembretes:** confirmar o bolo na quarta, buscar a decoração no sábado, separar as lembrancinhas.

## 3. Fiesta de disfraces (ES)

- **Invitados:** 45 invitados, 38 confirmados, concurso de disfraces.
- **Proveedores:** DJ, barra de bebidas, alquiler de luces.
- **Materiales:** pulseras de acceso, premios, vasos reutilizables, botiquín.
- **Recordatorios:** probar el sonido a las 17:00, pagar al DJ al final, devolver las luces el domingo.

## 4. Crystal core walkthrough

```sh
crystal run src/demo.cr   # prints a sample organization summary
crystal spec              # verifies the Organizer core
node tests/run.mjs        # smoke-tests the web interface
```

Adapt guests, vendors and supplies to your own celebration — the Organizer keeps everything local-first and trilingual (EN/PT/ES).
