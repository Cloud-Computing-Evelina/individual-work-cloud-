# Hands-on: обработка отзывов в AWS Step Functions

## Цель
Построить процесс: оценка ниже 3 — письмо менеджеру, остальные — успешное завершение, без числовой оценки — ошибка.

## Перед началом
- Аккаунт AWS, регион **eu-central-1**.
- Доступная почта.
- Включённый бюджет ZeroSpend.

## Шаги
1. SNS → Topics → Create topic → Standard, имя `ind-reviews-alerts`, тег `Lab = individual`.
2. Create subscription → Email → свой адрес → подтвердить по ссылке из письма.
3. Step Functions → Create state machine → Create from blank, имя `ind-review-flow`, тип Standard.
4. На вкладке Code вставить определение, заменив `<ACCOUNT_ID>` на номер своего аккаунта:

```json
{
  "QueryLanguage": "JSONPath",
  "StartAt": "CheckRating",
  "States": {
    "CheckRating": {
      "Type": "Choice",
      "Choices": [
        { "Not": { "Variable": "$.rating", "IsPresent": true }, "Next": "InvalidReview" },
        { "Not": { "Variable": "$.rating", "IsNumeric": true }, "Next": "InvalidReview" },
        { "Variable": "$.rating", "NumericLessThan": 3, "Next": "NotifyManager" }
      ],
      "Default": "GoodReview"
    },
    "NotifyManager": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:eu-central-1:<ACCOUNT_ID>:ind-reviews-alerts",
        "Message.$": "States.JsonToString($)"
      },
      "End": true
    },
    "GoodReview": { "Type": "Succeed" },
    "InvalidReview": { "Type": "Fail", "Error": "InvalidReview", "Cause": "rating is missing or not a number" }
  }
}
```

5. На вкладке Config: Create new role, тег `Lab = individual` → Create. Права выдаются через роль, ключи доступа не нужны.

## Проверка результата
Start execution с каждым входом:

| Вход | Ожидаемый результат |
|---|---|
| `{"id": "1", "rating": 1, "text": "Broken box"}` | NotifyManager, Succeeded, приходит письмо |
| `{"id": "2", "rating": 5, "text": "Great"}` | GoodReview, Succeeded |
| `{"id": "3", "text": "No rating"}` | InvalidReview, Failed |

## Удаление ресурсов
1. Удалить машину `ind-review-flow`.
2. Удалить подписку и тему `ind-reviews-alerts`.
3. IAM → Roles: удалить роль `StepFunctions-ind-review-flow-role-...` и созданную для неё политику.
4. Resource Groups → Tag Editor: проверить, что ресурсов с `Lab = individual` не осталось.
5. Через день проверить Billing and Cost Management.

## Источник
Amazon Web Services (2026). *Publish messages to Amazon SNS with Step Functions.* Available at: https://docs.aws.amazon.com/step-functions/latest/dg/connect-sns.html
