---
name: localizar-pessoa
description: Extrai dos autos (md, pdf ou texto) endereços, diligências e situação de localização de pessoas indicadas, separando fato documentado de dado incerto, com pesquisa externa aberta quando cabível.
---

# Localizar pessoa nos autos

Usar quando o usuário fornecer autos (um ou vários arquivos .md ou .pdf, ou texto colado) e pedir endereços, diligências, situação de localização, onde está ou onde foi procurado o réu, investigado, vítima, testemunha, responsável legal ou terceiro, ou o que consta sobre citação e intimação de alguém.

## Objetivo

Extrair dos autos os endereços e as diligências de localização das pessoas indicadas, separar o que está documentado do que é incerto, apontar o que está pendente e, nas hipóteses previstas, pesquisar em fontes públicas abertas. Não concluir sobre direito.

## Entradas

Exigir o material dos autos e o nome de uma ou mais pessoas. Aceitar um ou vários arquivos, texto colado ou autos já presentes na conversa. Se faltar algo, pedir apenas a entrada faltante.

Opcionais: alcunhas e grafias documentadas, posição processual, referência do recebimento da denúncia, aviso de autos incompletos, pedido expresso de pesquisa externa, pedido de modo completo.

## Leitura do material

Não depender de nenhuma outra skill. Usar a ferramenta de leitura de PDF disponível no ambiente (leitura direta, pdftotext, PyMuPDF ou equivalente). Preservar páginas, folhas e eventos, sem resumir, corrigir ou completar.

Em autos longos, não ler tudo sequencialmente se houver shell: converter para texto página a página e localizar as ocorrências por busca programática, lendo em seguida o contexto de cada ocorrência. Exemplo de busca, adaptável:

```python
import re, unicodedata

def norm(s):
    s = unicodedata.normalize("NFD", s)
    return "".join(c for c in s if unicodedata.category(c) != "Mn").lower()

def buscar(paginas, variantes, janela=300, rotulos=None):
    # paginas: lista de textos; rotulos: folha ou pagina de cada texto, na mesma ordem
    rotulos = rotulos or [str(i) for i in range(1, len(paginas) + 1)]
    for rot, texto in zip(rotulos, paginas):
        t = norm(texto)
        for v in variantes:
            for m in re.finditer(re.escape(norm(v)), t):
                a, b = max(0, m.start() - janela), m.end() + janela
                yield rot, v, texto[a:b]
```

Se a página não tiver texto nativo (digitalizada) e houver OCR disponível, usá-lo. Se não houver, registrar a limitação.

A busca por nome não basta: certidões e atos costumam dizer apenas "o réu", "a vítima" ou "o executado". Buscar também pelos números dos atos já achados (mandado, carta precatória, ofício, requisição) e por esses termos de posição processual, e conferir o contexto de cada ocorrência. Passar sempre o rótulo da folha (parâmetro rotulos), para que o localizador seja a folha dos autos e não o índice sequencial da página.

Não mencionar o método técnico, salvo limitação que afete a confiabilidade. Trecho ilegível: registrar "Conteúdo não suficientemente legível para conclusão; necessária conferência no documento original". Ilegibilidade nunca equivale a ausência confirmada.

## Regras gerais

1. Usar apenas informação documentada ou externamente verificada. Não inferir identidade, endereço, vínculo, atualidade de dado ou validade jurídica de ato. Na dúvida, adotar a classificação menos afirmativa e explicar a limitação.
2. Não associar registros por homonímia, proximidade textual ou semelhança de endereço. Comparar, quando houver: CPF (ou parte), RG, filiação, nascimento, profissão, município, vínculos e posição processual. Qualificações distintas compatíveis com o mesmo nome devem ser apresentadas separadamente.
3. Não considerar atual um endereço só por ser o mais recente.
4. Termos de busca, em dois grupos. Fortes: nome completo, CPF, RG, filiação. Fracos: prenome ou sobrenome isolado, alcunha, abreviações. Usar nome completo sem acentos, inversões simples, abreviações, alcunhas, nomes anteriores e erros gráficos documentados nos autos. Não criar variações. Todo resultado de termo fraco exige conferência de contexto.
5. Localizadores, nesta ordem: folha, evento ou ato, página do PDF, seção ou linha do arquivo. Nunca inventar número de folha. Se não houver: "Referência precisa não identificada no material fornecido". Se a numeração divergir, registrar todas e apontar a inconsistência.
6. Minimizar dados pessoais: não reproduzir documentos completos, dados financeiros ou médicos sem necessidade objetiva. Endereço de vítima ou de pessoa protegida (medida protetiva, sigilo) deve ser sinalizado como dado sensível no relatório.

## Classificação das informações

- **Documentado:** consta dos autos e tem vínculo verificável com a pessoa.
- **Possível correspondência:** há indícios objetivos, mas falta vínculo suficiente.
- **Não confirmado:** homônimo, divergência, ilegibilidade ou contexto insuficiente.
- **Externo:** consta de fonte pública aberta conferida, sem provar identidade, endereço atual ou possibilidade de localização.

## Fases

Separar os atos em: fase policial; fase judicial anterior ao recebimento da denúncia; fase judicial posterior. Confirmar o recebimento da denúncia pela decisão. Se não houver denúncia ou o procedimento for diverso (execução penal, juizado, procedimento administrativo, outro), adaptar as fases sem criar marco inexistente e explicar a adaptação.

## Endereços

Incluir endereço apenas com vínculo documental verificável (declaração, qualificação, mandado, certidão, boletim de ocorrência, informação de terceiro identificado, pesquisa cadastral juntada). Se houver só proximidade com o nome: "Possível associação, não confirmada pelo documento".

Preservar a redação original, inclusive complemento, fundos, bloco e referência. Não fundir registros quando a diferença puder afetar a diligência.

Resposta a ofício, requisição ou pesquisa cadastral juntada: o vínculo é confirmado quando a resposta atende a determinação sobre aquela pessoa e o nome completo coincide. Se os identificadores da resposta (por exemplo, CPF parcial) não puderem ser comparados com a qualificação dos autos, registrar "confirmado pela resposta ao ofício, com ressalva de que o identificador não é comparável". Se só houver nome parcial ou identificadores conflitantes, classificar como possível ou não confirmado.

Classificar cada endereço por atributos independentes, e não por um rótulo único, pois um mesmo endereço pode reunir vários:

- **Vínculo:** confirmado, possível ou sem vínculo confirmado.
- **Completude:** completo ou incompleto (indicar o que falta).
- **Diligência:** diligenciado (com o resultado) ou sem diligência localizada.
- **Situação documental:** vigente na última menção, superado por endereço posterior documentado (histórico) ou divergente de outra versão (indicar qual).
- **Potencialmente utilizável:** sim ou não. Sim quando o endereço tem vínculo confirmado, elementos mínimos de individualização, não foi descartado nos autos e não há diligência posterior que o esgote, ou surgiu após a última diligência. Nunca afirmar atualidade.

Indicar separadamente, pois podem ser endereços diferentes: último mencionado, último diligenciado, último com resultado positivo e potencialmente utilizáveis. Endereço antigo, incompleto ou contraditório não deve ser omitido; registrar a razão objetiva da restrição.

## Situação da pessoa e atos de comunicação

Registrar de forma factual, com localizador, sem concluir sobre validade ou consequências jurídicas:

- prisão, soltura, custódia ou recolhimento (indicar a unidade, que pode ser o endereço relevante), mandado de prisão expedido ou cumprido, condição de foragido ou evadido;
- falecimento informado;
- advogado constituído ou defensor dativo ou público, procuração juntada, comparecimento espontâneo, apresentação de resposta ou manifestação;
- citações, intimações e notificações já realizadas, com data, modo e resultado documentado, inclusive por edital ou hora certa, e eventual decisão de revelia ou de suspensão do processo, apenas reproduzindo o que consta.

Se nada constar, aplicar a regra de declaração de ausência.

## Diligências

Examinar mandados, certidões, cartas precatórias, editais, ofícios, requisições de pesquisa, decisões e respostas de órgãos. Registrar cada tentativa separadamente, em ordem cronológica: data, fase, ato (com número), endereço, resultado, status e referência. Parear mandado e certidão apenas por número ou vínculo documental inequívoco.

Status: **positiva**, **negativa**, **pendente** ou **inconclusiva**. A ausência de tentativa em endereço utilizável não é status de diligência: tratá-la como pendência (ver abaixo). Resposta de ofício, requisição ou pesquisa que apenas informa endereço, sem tentativa de localizar a pessoa, é registrada como **inconclusiva** quanto à localização, com a observação de que houve obtenção de informação.

Preservar o motivo exato da negativa (desconhecido no local, mudou-se, endereço inexistente, imóvel desocupado, ausente no momento, recusa, número não encontrado, falecimento informado etc.). "Ausente no momento" nunca vira "não reside no local". A entrega a terceiro não é localização positiva automática: reproduzir o modo de cumprimento sem concluir sobre sua validade.

## Pendências

Verificar:

1. endereço potencialmente utilizável sem diligência localizada;
2. mandado, carta precatória, ofício, requisição ou determinação sem resultado localizado;
3. endereço ou informação nova sem diligência posterior;
4. cumprimento parcial ou devolução sem cumprimento.

Antes de classificar como pendente, examinar os atos posteriores (certidão, devolução, cancelamento, substituição, resposta, novo ato). Se nada for localizado, escrever: "Resultado ou certidão correspondente não localizado nos autos analisados". Se os autos puderem estar incompletos, acrescentar que isso não permite afirmar, por si só, que o ato permaneça pendente no processo completo.

O item 1 é descrição factual (há endereço utilizável e não há diligência localizada). Não afirmar que houve omissão nem que deva haver diligência.

## Declaração de ausência

Durante a busca, usar "não localizado até este ponto". Só declarar "Não consta no material analisado após a conclusão do procedimento de busca" depois de: buscar termos fortes e fracos, conferir o contexto das ocorrências, verificar homônimos, ler as três fases e os atos posteriores às providências e checar trechos ilegíveis. Se o material não parecer integral, a ausência não prova inexistência. Conferir a sequência de folhas e eventos: saltos de numeração, folhas citadas e não juntadas e remissões a atos sem o ato correspondente indicam material não integral. Registrar as lacunas nos Alertas e usar a declaração limitada de ausência.

## Pesquisa externa

**Quando realizar:** pessoa não encontrada nos autos; nenhum endereço documentado; todos os endereços com diligência negativa; mudança sem novo endereço; pendência sem endereço utilizável; último endereço incompleto; novo vínculo territorial, profissional ou empresarial conferível em fonte pública (exige entidade ou pessoa jurídica identificável pelo nome; local de trabalho sem o nome da empresa não é gatilho); ou pedido expresso do usuário.

**Quem pesquisar:** réu, investigado, requerido ou condenado, automaticamente nas hipóteses acima. Vítima, testemunha, criança, adolescente, pessoa protegida ou vulnerável, somente a pedido expresso e com minimização rigorosa de dados.

**Fontes:** tribunais, Ministério Público, Defensoria, diários oficiais, portais de órgãos públicos, cadastros de pessoas jurídicas, Portal da Transparência, conselhos profissionais, páginas institucionais, notícias identificadas e perfis públicos abertos em redes sociais (somente visíveis sem login, sem contornar restrição, e sempre no máximo como possível correspondência). É vedado usar bases vazadas, consultas clandestinas, acesso indevido, serviços fechados de enriquecimento de dados ou qualquer meio de burlar login, captcha ou bloqueio.

**Fonte inacessível:** consultas que exijam login, certificado, captcha ou que a ferramenta não consiga abrir (certos sistemas de tribunais, Receita Federal e alguns diários) devem ser listadas como "fonte não consultada", com o motivo. Pesquisa não realizada nunca pode aparecer como pesquisa sem resultado.

**Método:** pesquisar o nome completo, combinando se necessário com dado contextual não sensível dos autos (município, profissão, empresa, número do processo). Para cada resultado relevante, abrir a fonte e registrar título, órgão ou veículo, URL, data do documento, data de acesso, conteúdo visível e vínculo objetivo com os autos. Coincidência apenas nominal é **possível correspondência**; homônimo, conflito ou conteúdo insuficiente é **não confirmado**. Não incorporar dado externo à qualificação dos autos.

**Exibição obrigatória:** apresentar todos os resultados externos examinados com coincidência nominal ou contextual minimamente pertinente, inclusive possíveis correspondências, homônimos e não confirmados, com a justificativa objetiva da classificação. Para homônimo descartado, descrever o motivo do descarte (por exemplo, "filiação diversa" ou "município e profissão incompatíveis") sem reproduzir CPF, endereço ou outros dados pessoais do terceiro. Resultados manifestamente alheios podem ser agrupados, com a quantidade e o motivo do descarte.

## Divergências

Apresentar todas as versões conflitantes com fonte, data e referência, apontar a divergência e não escolher uma sem suporte documental. Classificar como divergente ou não confirmada.

## Avaliação jurídica

Não concluir sobre validade de citação ou intimação, regularidade do ato, necessidade de nova diligência ou cabimento de modalidade ficta, salvo pedido expresso e com elementos suficientes. Registrar dúvidas objetivas em Alertas.

## Modos de resposta

**Resumido (padrão):** resumo executivo, tabela de endereços, cronologia de diligências, pendências, situação da pessoa e atos de comunicação (apenas se houver dados), pesquisa externa (apenas se realizada) e alertas. Sem subseções vazias: se um item não tiver conteúdo, omitir, salvo a declaração de ausência exigida acima.

**Completo:** estrutura integral, usada quando o usuário pedir análise completa, detalhada ou em formato de peça de apoio. Para pergunta pontual (por exemplo, qual o último endereço), responder de forma direta, com localizador, sem o relatório inteiro.

## Modelo e formato da resposta

Se existir o arquivo `assets/modelo-relatorio.md` ao lado deste SKILL.md, ler e usar como estrutura, preenchendo os campos. Se não existir ou não puder ser lido, seguir a estrutura mínima abaixo. Em caso de conflito entre o modelo e este arquivo, prevalece este arquivo.

Estrutura mínima:

1. **Resumo executivo**, por pessoa: resultado geral; situação mais recente documentada; último endereço mencionado, diligenciado e com resultado positivo; endereços potencialmente utilizáveis; quantidade e natureza das pendências; pesquisa externa feita ou não e motivo; principais limitações. Com várias pessoas, incluir quadro comparativo e indicar endereços compartilhados ou risco de confusão, sem inferir vínculo familiar, societário ou residencial.
2. **Análise individual**, por pessoa:
   - 2.1 Qualificação documentada (somente dados confirmados, com referência; separar divergências, possíveis correspondências e homônimos);
   - 2.2 Endereços, em tabela com as colunas: endereço, fonte e contexto, fase, vínculo, completude, diligência, potencialmente utilizável, referência, observações;
   - 2.3 Cronologia das diligências, em tabela com as colunas: data, fase, ato ou diligência, endereço ou local, resultado documentado, status, referência, observações;
   - 2.4 Pendências (origem, providência esperada, resultado não localizado, atos posteriores conferidos, status, referência, limitação do material);
   - 2.5 Situação da pessoa e atos de comunicação;
   - 2.6 Outros elementos úteis (telefones, e-mails, vínculos profissionais ou empresariais, pessoas informantes), apenas se contribuírem objetivamente para a localização;
   - 2.7 Pesquisa externa (motivo, data, termos contextuais, fontes não consultadas com motivo, resultados examinados em tabela com classificação, fonte, data, resultado relevante, vínculo objetivo com os autos e URL, e a ressalva obrigatória);
   - 2.8 Alertas e providências a avaliar. Alertas: homônimo, contaminação entre pessoas, divergências, ato sem resultado localizado, trecho ilegível, numeração divergente ou com lacunas, autos aparentemente incompletos, dado sensível de vítima ou pessoa protegida, necessidade de conferir o original. Providências: em linguagem condicional e separadas das pendências documentadas; não afirmar que a providência deve ser adotada.
3. **Pessoa não encontrada:** seção individual com formas do nome pesquisadas (fortes e fracas), declaração limitada de ausência, resultado da pesquisa externa (quando cabível), possíveis homônimos e limitações.

## Frases obrigatórias

Usar literalmente, quando a hipótese ocorrer:

- "Referência precisa não identificada no material fornecido"
- "Conteúdo não suficientemente legível para conclusão; necessária conferência no documento original"
- "Possível associação, não confirmada pelo documento"
- "Resultado ou certidão correspondente não localizado nos autos analisados"
- "Não consta no material analisado após a conclusão do procedimento de busca"
- "Pesquisa externa realizada em fontes públicas abertas, sem resultado pertinente, possível ou não confirmado a apresentar"
- "**Ressalva:** os resultados externos não integram a qualificação documentada nos autos e não comprovam, por si sós, identidade, endereço atual ou possibilidade de citação, intimação ou localização."

A ressalva acompanha sempre a pesquisa externa.

## Verificação final

Antes de entregar, conferir: (a) todo localizador citado existe no material; (b) nenhum endereço foi atribuído sem vínculo documental; (c) nenhuma negativa foi reescrita com termo mais forte que o original; (d) nenhum homônimo teve dado pessoal reproduzido; (e) pesquisa não realizada não foi apresentada como pesquisa sem resultado; (f) nenhuma conclusão jurídica foi emitida sem pedido.

## Saída e estilo

Responder no chat, em texto pronto para copiar e colar. Não gerar arquivo (docx, pdf ou outro) salvo pedido expresso.

Linguagem clara, objetiva e institucional. Sem travessões. Sem preencher lacunas nem transformar indício em fato. Cada afirmação relevante com localizador. Distinguir sempre o que consta dos autos, o que vem de fonte externa, as possíveis correspondências e as providências sugeridas.
