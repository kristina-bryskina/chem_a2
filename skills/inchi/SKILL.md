---
name: inchi
description: Получить стандартный InChIKey из SMILES при помощи RDKit.
---
1. Передай исходную строку без изменений в smiles_to_inchi.
2. Передай полный ответ первого инструмента в inchi_to_inchikey без изменений.
3. Верни только полученный InChIKey. При ошибке верни INVALID без повторов.
