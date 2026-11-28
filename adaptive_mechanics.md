# 5. Реализация адаптивных механик

| № | Механика | Тип |
|:-:|----------|-----|
| 5.1 | Адаптивное выпадение недостающего ингредиента | простая |
| 5.2 | Состояние кота-поставщика | простая |
| 5.3 | Адаптивное казино | простая |
| 5.4 | Серия идеальных заказов | простая |
| 5.5 | Адаптивное поведение клиента – FSM | **комплексная** |

---

## 5.1. Адаптивное выпадение недостающего ингредиента

> **Тип:** простая адаптивная механика

### Краткое описание

Игра отслеживает ситуации, когда клиент заказал определённый ингредиент, но у игрока его нет и он несколько раз не выпадает из купленных коробок.

### Действие игрока

Игрок получает заказ, для которого ему не хватает определённого ингредиента, после чего покупает коробки у поставщика.

### Анализ

Для каждого необходимого ингредиента игра отслеживает количество неудачных выпадений.

Если нужный ингредиент **два раза подряд** не выпал, система временно увеличивает вероятность его выпадения на **20 процентных пунктов**.

**Например:**

| Ситуация | Шанс салата |
|----------|:-----------:|
| Базовый шанс | 14% |
| Салат два раза подряд не выпал | **34%** |

После выпадения нужного ингредиента вероятность возвращается к базовой.

### Реакция игры

Следующая коробка имеет повышенную вероятность содержать нужный игроку ингредиент.

> Получение ингредиента не гарантируется, поэтому случайная генерация коробок сохраняется.

### Программная реализация

**Файл:** `кот Ахмед\BoxSupplier.cs`

#### 1.1. Учёт «пропусков» и повышение шанса

Поля и метод подсчёта:

```csharp
private readonly Dictionary<IngredientData, int> _missStreak = new();

private const float MissBoost = 3.16f;

public void RegisterMissed(IngredientData ing)
{
    if (ing == null || ing.isUnlimited) return;
    _missStreak.TryGetValue(ing, out int s);
    _missStreak[ing] = s + 1;
}
```

#### 1.2. Бросок с усилением веса

Вес ингредиента усиливается после 2 пропусков, при выпадении серия сбрасывается:

```csharp
private IngredientData RollIngredient()
{
    float total = 0f;
    foreach (var ing in possibleIngredients)
    {
        float weight = ing.dropWeight;
        if (_missStreak.TryGetValue(ing, out int streak) && streak >= 2)
            weight *= MissBoost;
        total += weight;
    }

    float roll = Random.Range(0f, total);
    IngredientData chosen = possibleIngredients[possibleIngredients.Length - 1];

    foreach (var ing in possibleIngredients)
    {
        float weight = ing.dropWeight;
        if (_missStreak.TryGetValue(ing, out int streak) && streak >= 2)
            weight *= MissBoost;

        roll -= weight;
        if (roll <= 0f)
        {
            chosen = ing;
            break;
        }
    }

    // сбрасываем серию для выпавшего ингредиента
    if (_missStreak.ContainsKey(chosen))
        _missStreak[chosen] = 0;

    return chosen;
}
```

#### 1.3. Кто вызывает `RegisterMissed`

**Файл:** `Для взаимодействия с едой и кухней\Fridge.cs`

```csharp
private void RegisterMissedFromOrder(List<IngredientData> incoming)
{
    ServiceWindow window = ServiceWindow.Instance;
    if (window == null || !window.HasActiveOrder) return;

    Order order = window.CurrentOrder;
    if (order == null || order.toppings == null) return;

    BoxSupplier supplier = BoxSupplier.Instance;
    if (supplier == null) return;

    foreach (IngredientData want in order.toppings)
    {
        if (want == null) continue;
        if (FridgeStock.Instance.Count(want) > 0) continue;   // уже есть в холодильнике
        if (incoming.Contains(want)) continue;                // выпал в этой коробке
        supplier.RegisterMissed(want);
    }
}
```

### Реализация в игре

1. Клиент заказывает бургер с салатом.
2. Салата нет в холодильнике.
3. Игрок покупает две коробки, в которых салат не выпадает.
4. Система показывает увеличение шанса с 14% до 34%.
5. После выпадения салата шанс возвращается к базовому.


---

## 5.2. Состояние кота-поставщика

> **Тип:** простая адаптивная механика

### Краткое описание

После продажи коробки поставщик переходит в состояние отдыха. Если игрок пытается слишком быстро заказать следующую коробку, увеличивается риск получения плохого ингредиента.

### Действие игрока

Игрок покупает коробку и сразу пытается купить ещё одну, не дожидаясь окончания отдыха поставщика.

### Анализ

После каждой продажи поставщик переходит в состояние `Resting` на **10 секунд**.

Если игрок покупает коробку в этот период, система определяет, что поставщик ещё отдыхает.

### Реакция игры

При покупке во время `Resting` появляется **40%** вероятность, что один случайный слот новой коробки будет заменён плохим ингредиентом.

Остальные четыре ингредиента генерируются по обычным правилам.

Если игрок ждёт окончания 10 секунд, коробка снова генерируется со стандартными вероятностями.

### Программная реализация

**Файл:** `кот Ахмед\BoxSupplier.cs`

#### 2.1. Поля состояния

```csharp
public float restSeconds = 10f;
[Range(0f, 1f)] public float riskyBadChance = 0.4f; // 40% шанс плохого слота при покупке во время отдыха

private float _restTimer;
private bool _isResting;
private bool _waitingForIdle; // ждём, пока анимация прыжка вернётся в Idle
private bool _jumpStarted;
private float _restWaitStart;
```

#### 2.2. Логика в `Update()`

Ожидание возврата в Idle и отсчёт отдыха:

```csharp
// после покупки: ждём, пока анимация прыжка закончится и Ахмед вернётся в Idle
if (_waitingForIdle)
{
    if (animator == null)
    {
        _waitingForIdle = false;
        StartRest();
    }
    else
    {
        AnimatorStateInfo st = animator.GetCurrentAnimatorStateInfo(0);

        // шаг 1: кот должен действительно войти в состояние Jump
        if (st.IsName(JumpStateName))
            _jumpStarted = true;

        // шаг 2: прыжок закончен, кот снова в Idle и переход не выполняется
        if (_jumpStarted && !animator.IsInTransition(0) && st.IsName(IdleStateName))
        {
            _waitingForIdle = false;
            _jumpStarted = false;
            StartRest();
        }

        // страховка на случай зависания
        if (_waitingForIdle && Time.time - _restWaitStart > 5f)
        {
            _waitingForIdle = false;
            _jumpStarted = false;
            StartRest();
        }
    }
}

if (_isResting)
{
    _restTimer -= Time.deltaTime;
    if (_restTimer <= 0f)
    {
        _isResting = false;
        _restTimer = 0f;
        if (messageText != null) messageText.text = "";
    }
    UpdateRestUI();
}
```

#### 2.3. Риск при покупке во время отдыха

Код в методе `BuyBox()`:

```csharp
// 4.1.2: покупка во время отдыха = шанс riskyBadChance на ОДИН случайный слот
int badSlot = (_isResting && Random.Range(0f, 1f) < riskyBadChance)
    ? Random.Range(0, slotsPerBox)
    : -1;

for (int i = 0; i < slotsPerBox; i++)
{
    IngredientData ing = (i == badSlot)
        ? (GetBadIngredient() ?? RollIngredient())
        : RollIngredient();
    box.contents.Add(ing);
}

// начинаем отдых только после возврата прыжка в Idle
_waitingForIdle = true;
_jumpStarted = false;
_restWaitStart = Time.time;
```

#### 2.4. Запуск отдыха

```csharp
private void StartRest()
{
    _isResting = true;
    _restTimer = restSeconds;
    UpdateRestUI();
}
```

#### 2.5. Обновление индикатора

Круг заполнения идёт от 1 к 0:

```csharp
private void UpdateRestUI()
{
    if (restBarRoot != null)
        restBarRoot.SetActive(_isResting);

    if (restCircleFill != null)
        restCircleFill.fillAmount = _isResting
            ? Mathf.Clamp01(_restTimer / restSeconds) // 1 -> 0 пока кот восстанавливается
            : 1f;

    if (restLabel != null)
        restLabel.text = "Ahmed is resting";
}
```

### Реализация в игре

1. Игрок покупает коробку.
2. Поставщик переходит в `Resting` на 10 секунд.
3. Игрок сразу покупает ещё одну.
4. Система активирует 40% риск плохого ингредиента.
5. После окончания `Resting` следующая покупка снова использует стандартные вероятности.

!![Фото](https://github.com/Polina766/Adaptive_mechanics_Perfect_Plate/blob/main/images/5_2.png.png)

---

## 5.3. Адаптивное казино

> **Тип:** простая адаптивная механика

### Краткое описание

Казино анализирует, насколько часто игрок выбирает один и тот же цвет, и постепенно увеличивает вероятность противоположного результата.

### Действие игрока

Игрок несколько раз подряд выбирает **Red** или **Black**.

### Анализ

Игра хранит количество последовательных ставок одного цвета: `RedStreak` или `BlackStreak`.

**Базовые вероятности:**

| Цвет | Вероятность |
|------|:-----------:|
| Red | 47,5% |
| Black | 47,5% |
| Green | 5% |

Если игрок **более трёх раз подряд** выбирает один и тот же цвет, каждая следующая такая ставка увеличивает вероятность противоположного цвета на **5 процентных пунктов**.

- Максимальное изменение составляет **20%**.
- Green всегда остаётся **5%**.
- Если игрок меняет выбранный цвет, серия сбрасывается.

### Реакция игры

Например, если игрок постоянно выбирает Red, вероятности постепенно могут измениться до:

| Цвет | Было | Стало |
|------|:----:|:-----:|
| Red | 47,5% | **27,5%** |
| Black | 47,5% | **67,5%** |
| Green | 5% | 5% |

Таким образом, постоянное повторение одной стратегии становится менее выгодным.

### Программная реализация

**Файл:** `Казик\Roulette.cs`

#### 3.1. Подсчёт серии одинаковых ставок

Код в методе `SpinRoutine()`:

```csharp
int streak = (bet == _lastBet && bet != RouletteColor.Green) ? _streak + 1 : 1;
_lastBet = bet;
_streak = streak;

RouletteColor result = Roll(bet, streak);
```

#### 3.2. Смещение шансов в зависимости от серии

```csharp
private RouletteColor Roll(RouletteColor bet, int streak)
{
    float red = redChance;
    float black = blackChance;
    float bonus = streak > 3 ? Mathf.Min(20f, (streak - 3) * 5f) : 0f;

    if (bet == RouletteColor.Red) { red -= bonus; black += bonus; }
    else if (bet == RouletteColor.Black) { black -= bonus; red += bonus; }

    float roll = Random.Range(0f, 100f);
    if (roll < red) return RouletteColor.Red;
    if (roll < red + black) return RouletteColor.Black;
    return RouletteColor.Green;
}
```

**Поля:** `_lastBet`, `_streak`, `redChance = 47.5`, `blackChance = 47.5` (строки 401–407).

### Реализация в игре

1. Игрок несколько раз подряд выбирает Red.
2. В тестовой сцене показывается `RedStreak`.
3. После третьей последовательной ставки начинают меняться вероятности.
4. Black постепенно получает дополнительный шанс.
5. Игрок выбирает Black – серия Red сбрасывается.

![Фото / видео](images/5_3.png)

---

## 5.4. Серия идеальных заказов

> **Тип:** простая адаптивная механика

### Краткое описание

Игра отслеживает последовательность идеально выполненных заказов и награждает игрока за стабильную хорошую игру.

### Действие игрока

Игрок выполняет несколько заказов подряд на ⭐⭐⭐⭐⭐

### Анализ

Игра хранит количество последовательных идеальных заказов.

Если два предыдущих заказа получили 5 звёзд и текущий заказ также получает 5 звёзд, активируется бонус серии.

Если игрок получает менее 5 звёзд, серия сбрасывается.

### Реакция игры

Третий идеальный заказ подряд получает **+20% к итоговым чаевым**.

**Например:**

| Чаевые до бонуса | Бонус серии | Итог |
|:----------------:|:-----------:|:----:|
| 16$ | +20% | **19.2$** |

### Программная реализация

**Файл:** `NPS\ServiceWindow.cs`

#### 4.1. Поле

```csharp
private int _perfectStreak;   // серия идеальных заказов (раздел 4.9.1)
```

#### 4.2. Бонус +20% после 3 подряд

Логика в методе `TryAccept()`, при ошибке серия сбрасывается:

```csharp
// бонус за серию идеальных заказов
if (result.stars == 5)
{
    _perfectStreak++;
    if (_perfectStreak >= 3)
    {
        tip = Mathf.CeilToInt(tip * 1.2f);
        HintUI.Instance.Show("Perfect streak! +20% tip");
    }
}
else
{
    _perfectStreak = 0;
}
```

#### 4.3. Сброс при проваленном заказе

Код в методе `Update()`:

```csharp
if (_orderTimer > CurrentPatience * 2f)
{
    HintUI.Instance.Show("The customer left");
    ReputationManager.Instance.AddReview(ReviewPoints[1]);
    _perfectStreak = 0;   // заказ провален — серия сбрасывается
    ...
}
```

### Реализация в игре

1. Первый заказ выполняется на 5 звёзд.
2. Второй заказ выполняется на 5 звёзд.
3. Третий также получает 5 звёзд.
4. Система начисляет дополнительные 20% чаевых.
5. Следующий заказ выполняется менее чем на 5 звёзд — серия сбрасывается.

![Фото / видео](images/5_4.png)

---

## 5.5. Адаптивное поведение клиента – FSM

> **Тип:** комплексная адаптивная механика

### Краткое описание

Перед появлением нового клиента система анализирует результаты последних трёх заказов игрока: качество блюд и среднее время их выполнения.

В зависимости от этих данных определяется терпеливость следующего клиента.

После появления NPC его дальнейшее поведение управляется **FSM**.

### Действие игрока

Игра отслеживает:

- качество последних трёх заказов;
- скорость их выполнения;
- время ожидания текущего клиента;
- Quality Score текущего блюда;
- серию идеальных заказов.

### Анализ

Перед появлением следующего клиента рассчитываются `AverageOrderRating` и `AverageServiceTime`.

После этого выбирается тип клиента:

| Тип клиента | Когда выбирается | Терпение `T` |
|-------------|------------------|:------------:|
| **Patient** | игрок часто ошибается или готовит медленно | 140 сек |
| **Normal** | стандартный клиент | 120 сек |
| **Demanding** | игрок стабильно готовит быстро и качественно | 100 сек |

> Demanding-клиент может оставить дополнительно **+2$** чаевых.

### FSM клиента

После получения заказа начинается отсчёт времени.

Используется переменная `T` – время терпения текущего клиента.

| Состояние | Условие | Стандартный клиент (T = 120) |
|-----------|---------|:----------------------------:|
| **Calm** | `Time < T - 20` | 0–99 сек |
| **Worried** | `Time >= T - 20` и `Time < T` | 100–119 сек |
| **Angry** | `Time >= T` и `Time < 2T` | 120–239 сек |
| **Aggressive / Leave** | `Time >= 2T` | 240+ сек |

#### State 1 – Calm

**Условие:** `Time < T - 20`

Клиент спокойно ждёт заказ.

Для стандартного клиента: 0–99 секунд.

NPC находится в обычной idle-анимации, штрафов нет.

#### State 2 – Worried

**Условие:** `Time >= T - 20` и `Time < T`

Для стандартного клиента: 100–119 секунд.

Клиент начинает нервничать и проигрывает недовольное мяуканье.

Это предупреждает игрока, что время терпения клиента почти закончилось.

#### State 3 – Angry

**Условие:** `Time >= T` и `Time < 2T`

Для стандартного клиента: 120–239 секунд.

Клиент становится злым и проигрывает более громкое недовольное мяуканье.

Он всё ещё принимает приготовленный заказ.

> Даже в этом состоянии идеально приготовленный бургер может получить ⭐⭐⭐⭐⭐, однако бонус за быстрое обслуживание уже не применяется.

#### State 4 – Aggressive / Leave

**Условие:** `Time >= 2T`

Для стандартного клиента: 240+ секунд.

Клиент окончательно теряет терпение.

NPC:

- проигрывает агрессивную анимацию;
- бросает в игрока помидор;
- громко мяукает;
- покидает ресторан.

> Заказ считается проваленным. Игрок не получает оплату и чаевые.

### Реакция клиента на Quality Score

После передачи готового блюда клиент также реагирует на его качество.

| Quality Score | Реакция клиента |
|:-------------:|-----------------|
| **100** | клиент доволен, заказ получает ⭐⭐⭐⭐⭐ |
| **55–99** | нейтральная или слегка недовольная реакция |
| **менее 55** | негативная реакция клиента |

### Реакция игры

В отличие от простой механики здесь используется сразу несколько параметров.

Игра сначала анализирует предыдущие заказы и выбирает подходящее значение `T` для следующего клиента.

После этого FSM переключает состояния NPC:

**Calm → Worried → Angry → Aggressive / Leave**

### Программная реализация

**Файлы:** `NPS\ServiceWindow.cs` и `NPS\Customer.cs`

#### 5.1. Тип клиента и терпение

**Файл:** `ServiceWindow.cs`

```csharp
public enum CustomerType { Patient, Normal, Demanding }

[SerializeField] private float patience = 120f;          // Normal
[SerializeField] private float patientPatience = 140f;   // Patient
[SerializeField] private float demandingPatience = 100f; // Demanding

private CustomerType _currentType = CustomerType.Normal;

public float CurrentPatience
{
    get
    {
        switch (_currentType)
        {
            case CustomerType.Patient: return patientPatience;
            case CustomerType.Demanding: return demandingPatience;
            default: return patience;
        }
    }
}
```

#### 5.2. FSM настроений (`GetMood`)

Переходы: **Calm → Worried → Angry → Aggressive**

```csharp
private Mood GetMood(float t)
{
    float limit = CurrentPatience;
    if (t < limit - 20f) return Mood.Calm;
    if (t < limit) return Mood.Worried;
    if (t < limit * 2f) return Mood.Angry;
    return Mood.Aggressive;
}
```

Применение в `Update()`:

```csharp
_orderTimer += Time.deltaTime;
_customer.SetMood(GetMood(_orderTimer));

if (_orderTimer > CurrentPatience * 2f)   // Aggressive / Leave
{
    HintUI.Instance.Show("The customer left");
    ReputationManager.Instance.AddReview(ReviewPoints[1]);
    _perfectStreak = 0;
    _orderTaken = false;
    _customer.Leave(1, false, exitPoint.position, ClearCustomer);
}
```

#### 5.3. Сбор данных последних 3 заказов

Код в методе `TryAccept()`:

```csharp
float f = _orderTimer / CurrentPatience;   // доля терпения, а не абсолютные секунды
...
_lastScores.Add(result.score);
_lastTimes.Add(f);
if (_lastScores.Count > 3)
{
    _lastScores.RemoveAt(0);
    _lastTimes.RemoveAt(0);
}

UpdateNextCustomerPatience();
```

#### 5.4. Выбор типа следующего клиента

```csharp
private void UpdateNextCustomerPatience()
{
    if (_lastScores.Count < 3) return;

    float avgScore = 0f;
    foreach (float s in _lastScores) avgScore += s;
    avgScore /= _lastScores.Count;

    float avgTime = 0f;
    foreach (float t in _lastTimes) avgTime += t;
    avgTime /= _lastTimes.Count;

    if (avgScore < 55f || avgTime > 0.9f)
        _currentType = CustomerType.Patient;      // ошибается или готовит медленно
    else if (avgScore >= 80f && avgTime < 0.6f)
        _currentType = CustomerType.Demanding;    // быстро и качественно, +2$
    else
        _currentType = CustomerType.Normal;
}
```

Бонус Demanding (в `TryAccept()`):

```csharp
if (_currentType == CustomerType.Demanding)
{
    tip += 2;
}
```

#### 5.5. Визуальная часть FSM — смена мимики

**Файл:** `Customer.cs`

```csharp
public void SetMood(Mood mood)
{
    if (_mood == mood) return;
    _mood = mood;

    if (faceRenderer == null || moodMaterials == null || moodMaterials.Length == 0) return;

    int index = (int)mood;
    if (index >= moodMaterials.Length)
    {
        index = mood == Mood.Happy ? (int)Mood.Calm
              : mood == Mood.Upset ? (int)Mood.Angry
              : moodMaterials.Length - 1;
    }

    if (index < 0 || index >= moodMaterials.Length) return;

    Material[] mats = faceRenderer.sharedMaterials;
    mats[faceMaterialIndex] = moodMaterials[index];
    faceRenderer.sharedMaterials = mats;
}
```

#### 5.6. Реакция на качество блюда

Код в методе `LeaveRoutine()`:

```csharp
if (served) SetMood(starCount >= 5 ? Mood.Happy : starCount >= 3 ? Mood.Calm : Mood.Upset);
...
if (served)
{
    animator.SetTrigger("Eat");
    yield return new WaitForSeconds(2.5f);
    if (starCount >= 4)
    {
        animator.SetTrigger("Happy");
        yield return new WaitForSeconds(1.2f);
    }
}
```

### Демонстрация комплексной механики

Для демонстрации необходимо показать несколько ситуаций:

1. **Сценарий 1.** Игрок последние заказы выполняет медленно или с ошибками. Следующий клиент создаётся как Patient с `T = 140`.
2. **Сценарий 2.** Игрок стабильно выполняет заказы быстро и качественно. Следующий клиент создаётся как Demanding с `T = 100`.
3. **Сценарий 3.** У обычного клиента показать переходы: Calm → Worried → Angry → Aggressive / Leave.
4. **Сценарий 4.** Передать клиенту блюда с разным Quality Score и показать соответствующую реакцию NPC.

