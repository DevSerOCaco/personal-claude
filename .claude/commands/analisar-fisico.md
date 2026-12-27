---
description: Analisa fotos do físico (frente, lado, costas) para apontar pontos fortes, pontos a desenvolver e assimetrias, e sugerir prioridades de treino
argument-hint: "[fotos anexadas ou caminhos das imagens]"
---

# /analisar-fisico

Entrada: `$ARGUMENTS`. Fotos anexadas na conversa, caminhos de imagens, ou nada (nesse caso, explique o protocolo de fotos e peça as imagens).

Siga o protocolo do `CLAUDE.md` (sincronizar, identificar, ler a base) e, com rigor, a seção 5 (Segurança), inclusive as regras de **fotos do físico**.

## 1. Pré-condições
- Se `dados/perfil.md` não existir: sugira `/onboarding` e pare.
- Se a pessoa tiver **menos de 18 anos** (pela `data_nascimento`): não faça a análise. Explique com gentileza que esse recurso é só para adultos.
- Leia perfil (objetivo, prioridades, restrições), `conhecimento.md` e a análise anterior em `dados/analises/`, se houver.

## 2. Consentimento (toda vez, antes de olhar qualquer foto)
Explique em poucas linhas e peça confirmação:
- A análise é **opcional** e aponta o desenvolvimento **relativo** dos grupamentos (pontos fortes e pontos a desenvolver), assimetrias e postura aparente, para ajudar a escolher prioridades de treino.
- Ela **não** mede % de gordura, **não** revela genética e **não** é avaliação clínica nem postural.
- Por padrão, **as fotos não são salvas no repositório**: fica só a análise em texto. Guardar as fotos é opcional e só acontece se a pessoa pedir.

Sem confirmação, não analise. Registre a data em `consentimento_em`.

## 3. Protocolo de fotos
Se ainda não vieram fotos, ou se vieram fora do padrão, oriente:
- **Vistas:** frente, lado (de preferência o direito) e costas. A pessoa pode enviar só as que se sentir à vontade.
- **Roupa:** roupa de treino justa que mostre o contorno (ex.: top e short, ou sunga/short). Nunca peça nudez.
- **Posição:** em pé, relaxada, braços soltos ao lado do corpo, pés na largura do quadril, sem contrair. Uma foto contraída é opcional, além das relaxadas.
- **Câmera:** na altura do umbigo, a ~2–3 m, sem zoom, sem filtro, corpo inteiro no quadro.
- **Padronização:** mesma luz, horário (de preferência de manhã, antes de comer e de treinar) e local das fotos anteriores. Sem isso, a comparação entre datas perde valor.
- **Data:** pergunte em que dia as fotos foram tiradas, se não for hoje.

Se uma foto não permite avaliar algo (luz ruim, ângulo, roupa larga), diga isso em vez de supor.

## 4. Analisar
Por vista, descreva só o que é **visível**:
- **Pontos fortes:** grupamentos visivelmente bem desenvolvidos em relação ao restante.
- **Pontos a desenvolver:** grupamentos menos desenvolvidos em relação ao restante e ao objetivo da pessoa (ex.: deltoide lateral pouco marcado em relação ao peitoral; glúteo pouco desenvolvido em relação à coxa).
- **Assimetrias** entre lados (ombros, quadril, braços, coxas).
- **Observações posturais** aparentes (ex.: ombros projetados à frente, maior curvatura lombar aparente), sempre como observação.

Regras de linguagem:
- Neutra e técnica: fale de **desenvolvimento muscular relativo e proporções**, nunca de beleza, de "corpo bonito/feio" ou de "defeitos".
- **Não estime % de gordura nem peso.** Se a pessoa perguntar, diga que a foto não mede isso e indique a avaliação física (`/nova-avaliacao`).
- Não atribua o que vê à **genética**: o que aparece é o resultado de genética, histórico de treino, gordura corporal e postura, juntos.
- Relacione cada ponto ao objetivo e às prioridades do perfil, e respeite as restrições (uma dor no ombro limita como priorizar ombros).
- Seja breve: o usuário muitas vezes está no celular.

## 5. Segurança
- Algo que pareça clínico (inchaço, deformidade, assimetria muito acentuada, curvatura acentuada da coluna, lesão de pele): **não diagnostique**. Diga que vale mostrar a um médico ou fisioterapeuta e registre em `encaminhamento`.
- Se a conversa mostrar sofrimento com a imagem corporal (autocrítica intensa, desejo de perder peso muito rápido, comportamento alimentar restritivo): acolha, **não reforce** a cobrança, não sugira metas estéticas agressivas e recomende apoio profissional (psicólogo, nutricionista). Isso vale mais do que concluir a análise.

## 6. Mostrar e confirmar
Apresente um resumo curto (pontos fortes, pontos a desenvolver, assimetrias, postura, prioridades sugeridas) e pergunte se a pessoa concorda ou quer corrigir algo (ela conhece o próprio corpo e o histórico de lesões).

## 7. Salvar
1. `dados/analises/AAAA-MM-DD.md` a partir de `templates/analise-visual.md` (data das fotos). Se já existir um arquivo com essa data, pergunte se deve substituir.
2. **Fotos:** por padrão, não salve. Só se a pessoa pedir explicitamente: avise que imagens no Git ficam para sempre no histórico (mesmo se apagadas depois) e aumentam o tamanho do repositório; com a confirmação, salve em `dados/analises/fotos/AAAA-MM-DD-{vista}.jpg`, preencha `fotos_salvas: true` e `arquivos_fotos`.
3. **Comparar** com a análise anterior, se existir e se as condições forem comparáveis (`condicoes_padronizadas`). Caso contrário, diga que a comparação não é confiável.
4. `dados/conhecimento.md`: só fatos duradouros (ex.: assimetria que se repete em duas análises, ou confirmada pela pessoa).
5. **Não altere o plano nem o perfil por conta própria.** Se as prioridades sugeridas forem diferentes das do perfil, pergunte se a pessoa quer atualizá-las (fluxo do `/atualizar-perfil`, com histórico) e sugira `/montar-treino` para refletir isso no próximo plano.
6. Commit: `analise: AAAA-MM-DD` + push.
