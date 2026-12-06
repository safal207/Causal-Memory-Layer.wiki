# Почему агент имел право это сделать?

**Коротко:** результат инструмента говорит, что произошло. Запись о разрешении говорит, что было разрешено. Causal Memory Layer (CML) проверяет связи между такими записями.

## Один результат, два журнала

| Сценарий | Результат | Что видно при проверке |
| --- | --- | --- |
| A | Письмо отправлено | Действие ссылается на запись, разрешающую этот текст и этого получателя. |
| B | Письмо отправлено | Действие ссылается на разрешение, но самой записи в журнале нет. |

Во втором случае журнал не подтверждает разрешение, но это не доказывает, что согласия никогда не было. И даже если связанная запись есть, важно её содержание: разрешение **на черновик** не означает разрешение **на отправку**.

## Проверить на примере

Команды запускаются из корня репозитория в виртуальном окружении Python 3.10+:

```bash
python -m pip install -e .
python examples/crewai_style_causal_audit.py
python examples/agent_approval_lineage_audit.py
```

1. [Демонстрация отсутствующего звена](https://github.com/safal207/Causal-Memory-Layer/blob/main/examples/crewai_style_causal_audit.py): ищите `CML-AUDIT-R1-MISSING_PARENT`. Пример использует формат в стиле CrewAI, а не официальную интеграцию.
2. [Демонстрация цепочки разрешений](https://github.com/safal207/Causal-Memory-Layer/blob/main/examples/agent_approval_lineage_audit.py): в одном сценарии цепочка связна, но не содержит нужных разрешений; в другом эти записи присутствуют.

Примеры проверяют синтетические записи. Письма не отправляются, описанные действия не выполняются. Успешная проверка означает, что предоставленные записи удовлетворили настроенным правилам, а не что журнал полон, безошибочен или отражает внутренние мотивы модели.

## English: Why was the agent allowed to do that?

Two synthetic traces can report the same successful send. In one, the action links to an approval covering the exact recipient and message. In the other, the referenced approval is absent. CML audits that recorded chain; it does not infer a model’s motives or prove that the provided trace contains every real-world effect. Run the two demos above to see the distinction between a missing parent and a connected chain without the required approval.

[Full version and examples in the repository](https://github.com/safal207/Causal-Memory-Layer/blob/796cc4b3d0caf8c29b2ad3ab7fbabbd476f07669/docs/wiki/agent-action-causality.md) · [W3C PROV-DM: background on provenance](https://www.w3.org/TR/prov-dm/)
