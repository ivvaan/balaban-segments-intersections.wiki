Here is the translation of the text, formatted in GitHub Markdown for better structure and readability.

***

# Split Function Documentation

The `Split` function detects the majority of intersections and consumes the largest portion of CPU time. For this reason, in the new implementation for the fast Balaban algorithm, it has been heavily optimized—especially for the case of straight-line segments. This may make the code difficult to perceive and somewhat convoluted.

We will begin the analysis with the variant described in the article. The `Split` function in the memory-saving algorithm (see `mem_save_finder.h`, *Suboptimal Algorithm with Smaller Memory Usage*) and the `Split` function in `intersection_finder.cpp` (*Old-implementation*) are close to this description.

## Prerequisites

*   **Current Array $L$:** Contains segments intersecting the left side of the current stripe.
*   **Ordering:** This array is ordered by ascent relative to $<_l$ (y-coordinate on the left).
*   **Array $Q$:** Contains the set of already built Stairs and a pointer to the position before the first free element in it.

## Objectives

1.  **Split $L$ into:**
    *   A new set of Stairs $D$, placing its steps into $Q$ starting from the free position.
    *   A new array $L'$ while preserving order (the latter is easy if segments are processed in the order already existing in $L$).
2.  **Find intersections** between $D$ and $L'$.
3.  **Estimate intersections ($K$):** Determine (approximately) the number of intersections $K$ found by the `Split` procedure to decide whether to split the stripe.
    *   *Note:* This stage is linked only to the decision of splitting the stripe; actual intersection finding occurs precisely and is derived from the algorithm via registration!

## Algorithm Overview

For high efficiency, it proved beneficial to partially mix stages 1 and 2. Specifically, `Split` consists of two large loops:
1.  **First Loop:** Performs the splitting and finds all intersections "down the stairs".
2.  **Second Loop:** Finds intersections "up the stairs".

Before starting the loops, we set $K=0$.

### First Loop: Down the Stairs

The first loop moves through the ordered array $L$, maintaining a partially built Stairs $D$ (the part lying below the current segment relative to $<_l$) and a partially created $L'$ which is written over $L$ (since $|L'| \le |L|$, writing in place does not corrupt the current segment).

For each processed segment of array $L$ (let's call it `cur_seg`), the following manipulations are performed:

1.  **Set Current:** The segment is set as current for the `SegmentsColl` collection.
2.  **Find "Down" Intersections:** Intersections of `cur_seg` with the constructed part of Stairs $D$ are found. This uses either:
    *   `SegmentsColl.FindCurSegIntDownWith(step)` (or `IntersectionsInCurStripe(step, cur_seg)` in the old implementation), which finds intersections with a specific `step` and is called in a loop until steps run out or a step is found that the current segment does not intersect.
    *   `SegmentsColl.FindCurSegIntDownWith(*first, *last)`, which takes a range from the first to the last step of the built part of $D$. `SegmentsColl` handles the loop over steps, allowing for better optimization and internal representation knowledge.
3.  **Update Counter:** In any case, we identify the first step of $D$ that `cur_seg` *does not* intersect. By subtracting its index from the index of the topmost step, we get the number of found intersections $k$ and add it to $K$.
4.  **Process Intersecting Segments ($k \neq 0$):**
    *   The `cur_seg` is placed into $L'$.
    *   **Non-Straight Segments:** Must be processed in the second large loop to find intersections with the currently unbuilt part of Stairs $D$. To do this, record the current size of $D$ into a position array. This size represents the step number (minus one) from which the search "upwards" must start in the second loop. The position array is stored in the "tail" of $Q$ to save memory (though a separate array could simplify the algorithm). Depending on the implementation, it might also be added to an array of segments requiring further processing ($R$).
    *   **Straight Segments:** Do not require further processing in the second loop as they cannot intersect the not-yet-built part of the stairs. Two solutions exist:
        *   Place segments requiring processing in a separate array (so `cur_seg` is done).
        *   Mark segments *not* requiring processing. This is done in `mem_save_finder.h`, where `INT_MAX` is written to the corresponding `cur_seg` slot in the position list.
    *   After processing `cur_seg`, proceed to the next segment (Step 1).

**If $k = 0$ (No intersections down):**

5.  **"Long" Segment:** If `cur_seg` does not contain endpoints within the current stripe, add it as the next step to Stairs $D$ and proceed to the next segment (Step 1).
6.  **"Short" Segment:** If you are reading this line, ~~you are the resistance~~ it means the segment `cur_seg` contains a right endpoint in the current stripe and does not intersect with the current Stairs $D$.
    *   It is placed in $L'$.
    *   Its position is recorded in the position array.
    *   Depending on implementation, it is placed in the list of segments requiring processing ($R$).
    *   Proceed to the next segment (Step 1).

### Second Loop: Up the Stairs

After the first loop, we have a fully built Stairs $D$ and array $L'$, and intersections "down the stairs" ($D$ vs $L'$) are found. Now we need to find intersections "up the stairs".

**Setup:**
1.  We have the position array for $L'$ segments requiring processing. These positions currently point to the step *below* the first step where processing should start. We can shift the $D$ start pointer by one position to fix this with a single operation!
2.  **Handling Processing List:**
    *   In implementations with array $R$ (`CFastIntFinder::Split`, `CIntersectionFinder::Split`), $R$ contains segments from $L'$ requiring processing.
    *   In implementations without $R$ (`CMemSaveIntFinder::Split`, `CIntersectionFinder::msSplit`), all segments in $L'$ are scanned, but those with `INT_MAX` in the position list are skipped.

**Execution:**
The second loop iterates through all segments requiring processing:
1.  Set the segment as current `cur_seg` for `SegmentsColl`.
2.  Retrieve `loc` from the position array—its starting position in $D$ for the upward search.
3.  Call `SegmentsColl.FindCurSegIntUpWith(loc)` loop until steps run out or a non-intersecting step is found. Alternatively, a single call to `SegmentsColl.FindCurSegIntUpWith(*loc, *last)` handles the loop internally.

*Note:* Updating the counter $K$ in the second loop is optional. It slightly affects overall speed but unpredictably (sometimes faster, sometimes slower), leaving the average speed unchanged.

## Stripe Cutting Decision

Finally, we decide whether to cut the current stripe or not by setting the `dont_cut_stripe` flag.

*   **Criterion:** If $K > |L'| + \text{cut\_margin}$, set `dont_cut_stripe = true`.
*   **Logic:** `cut_margin` is a small number (experimentally, 24 works well). If we don't cut the stripe and run `Split` again, we incur costs proportional to $|L'|$ (due to the first loop over $L'$). The "revenue" is the found intersections. We estimate the revenue using $K$ (found this time). Thus, we avoid cutting if expected revenue covers expected costs with some margin.
*   *Reminder:* $K$ (and $k$) is a fast estimate needed only for this decision; real intersections are found precisely by functions like `FindCurSegInt...`.

## Micro-Optimizations

These optimizations complicate the code in recent versions (`CFastIntFinder`).

### 1. Straight vs. Non-Straight Splitting
The `Split` procedure is divided into two variants: for straight and non-straight segments.
*   **Justification:** For non-straight segments, *all* segments in $L'$ require processing in the second loop ("up") because, by curving, they can intersect both the upper and lower parts of the stairs. Therefore, no separate list or marking is needed, simplifying and slightly speeding up the procedure.

### 2. Processing Initial Short Segments (Straight only)
A phase for processing "short" segments at the beginning of $L$ is introduced.
*   While Stairs $D$ is empty, a short segment doesn't need checking; it just needs to be placed in $L'$. Since $L'$ overwrites $L$, this means simply leaving it in place. If $L$ starts with short segments, they are processed in a very simple loop with just 2-3 operations until the first long segment is met.

### 3. Sentinels (Loop Optimization)
Inside the first loop ("down"), there is a sub-loop over the steps of the stairs. In distributions with quadratic intersections, this runs frequently. It checks two exit conditions: lack of intersection and end of stairs.
*   **Optimization:** We can eliminate the "end of stairs" check using **Sentinels** (see [Wikipedia: Sentinel value](https://en.wikipedia.org/wiki/Sentinel_value)).
*   `SegmentsColl` *can* (but is not required to) have a `get_sentinel` method returning indices of bottom and top sentinel segments.
*   If available, `Split` installs bottom and top sentinels for Stairs $D$.
*   `SegmentsColl` functions (`FindCurSegInt...`) can then omit the `last` argument and the "end of stairs" check.
*   **RAII:** Installing the bottom sentinel replaces a step of the previous stairs. The `CSentinel` class (RAII principle) ensures the step is restored upon exiting the loop.
*   Memory allocation accounts for $O(1)$ extra slots for sentinels.

### 4. Guards (Termination Optimization)
Some segments identified in the "down" loop as needing "up" processing might actually lie entirely above the last step of Stairs $D$.
*   When processing "up", if we encounter such a segment, we should exit the loop immediately (since all remaining ones will be even higher).
*   **Optimization:** We check two values: is the segment above the last step, and are there segments left to process?
*   By applying the same concept, we install a **Guard**.
*   **Guard vs. Sentinel:** A Sentinel is a pseudo-segment from `SegmentsColl`. A **Guard** is simply the index of the top step of Stairs $D$ and is not tied to `SegmentsColl`.
*   We place the Guard at the end of the position array. This guarantees loop interruption, allowing us to check only the first condition (segment position relative to the top step).

# Split

## Purpose and Importance

The `Split()` procedure is the **core engine** of the Balaban intersection-finding algorithm. It:
- **Detects the majority of segment intersections**
- **Consumes the most CPU time** 
- Determines whether to subdivide the current vertical stripe

Due to its critical performance role, the implementation in the modern version 
(especially for line segments) is **highly optimized**, which makes the code complex 
and sometimes difficult to understand.

We'll start with the algorithm as described in the original research paper, then explain 
the optimizations used in the current implementation.

## Algorithm Overview

### Input Preconditions

Before calling `Split()`, the following conditions must be satisfied:

1. **Array L**: Contains segments crossing the left boundary of the current stripe
2. **Ordering**: Array L is sorted by vertical ordering at the left edge (denoted as **<_l**)
3. **Array Q**: Contains previously constructed staircases (ladders), with a pointer to the **last used position**

### Goals

I. **Partition L** into:
   - **New staircase D**: Steps added to Q (starting from the free position)
   - **Remaining array L'**: Segments not part of the staircase (in original order)

II. **Find intersections** between D and L'

III. **Estimate K**: The **approximate** count of intersections found by `Split()`
   - Used only to decide whether to subdivide the stripe
   - **Actual intersection detection** happens precisely through segment collection callbacks

VI. **Set dont_cut_stripe flag**: Determine if stripe subdivision is needed

---

## Algorithm: Two-Phase Structure

For efficiency, `Split()` interleaves steps I and II. It consists of **two main loops**:

### Phase 1: Scan Down (Extract Staircase and Find Lower Intersections)

**Initialization**: 
- Set **K = 0** (intersection counter)
- Process array L sequentially

**For each segment `cur_seg` in L**:

**Step 1**: Set the segment as current in the collection `segments.SetCurSegCutBE(cur_seg);`

**Step 2**: Find intersections between `cur_seg` and the **already-built part** of staircase D

Two search strategies available:

- **Option A** (simple): Call `FindCurSegIntDownWith(step)` in a loop over all the staircase steps
- **Option B** (vectorized): Call `FindCurSegIntDownWith(*first, *last)` passes entire staircase range to 
segment collection class
  - the class may implement optimized loop with faster intersection detection
  - Reduces function call overhead

**Step 3**: Determine intersection count
```
k = index_of_top_step - index_of_first_non_intersecting_step 
K += k  // accumulate global count
```
**Step 4**: Classify and process the segment based on **k** and coverage

Функция Split обнаруживает большинство пересечений и потребляет самую большую часть процессорного времени.

По этой причине в новой имплементации для быстрого алгоритмы Балабана она очень сильно оптимизирована, 
особенно для случая прямолинейных отрезков, что возможно делает её сложной для восприятия и запутанной.

Мы начнём разбор с варианта, изложенного в статье. К нему близка  функция Split в алгоритме с экономией
памяти (Suboptimal Algorithm with Smaller Memory Usage) см. mem_save_finder.h и функция Split в
intersection_finder.cpp (Old-implementation).


Предусловия:
- дан текущий массив отрезков пересекающих левую сторону текущей полосы - L.
- Этот массив упорядочен по возрастанию относительно <_l
- есть массив Q, содержащий набор уже построенных лестниц и есть указатель на позицию __перед первым свободным__ элементом в нём

Необходимо:

1. Расщепить L на:
	- новую лестницу D, поместив её ступени в Q начиная со свободной позиции
	- Новый массив L' с сохранением порядка (последне легко если обрабатывать отрезки в уже имеющемуся в L порядке)
2. Найти пересечения D и L'
3. Узнать (можно приблизительно) количество найденных процедурой Split пересечений **K** и решить стоит ли расщеплять полосу. 
**Этот этап связан только с решением о расщеплении полосы, настоящее нахождение пересечений присходит точным
образом и выводится из алогоритма через регистрацию!!!**

Для высокой эффективности процедуры оказалось выгоднее частично смешать этапы 1 и 2. А именно:
Split состоит из двух больших циклов. Первый цикл выполняет расщепление и нахождение всех 
пересечений "вниз по лестнице". После чего второй цикл находит пересечения "вверх по лестнице".

Перед запуском циклов устанавливаем  **K=0**. Первый цикл движется по упорядоченному массиву L имея частично построенную лестницу D (ту часть, что лежит
ниже текущего отрезка относительно <_l) и частично созданное L' которое записывается поверх L (в силу того
что в |L'|<=|L| эта запись поверх не повреждает текущий отрезок). 

С очередным обрабатываемым отрезком массива L, пусть он называется cur_seg, производятся следующие манипуляции:
1.Отрезок устанавливается текущим для коллекции всех отрезков SegmentsColl.
2. Находятся пересечения отрезка cur_seg с построенной частью лестницы D. Для этого используется:
	-либо функция SegmentsColl.FindCurSegIntDownWith(step) (или в старой реализации IntersectionsInCurStripe(step,cur_seg)), 
	которая находит пересечения текущего отрезка со ступенью step и вызывается в цикле, пока не кончатся 
	ступени или не будет найдена ступень которую текущий отрезок не пересекает.
	-либо функция SegmentsColl.FindCurSegIntDownWith(*first,*last), в которую подаётся целый диапазон от первой
	до последней ступени построенной части лестницы D и за изложенный выше цикл по ступеням отвечает уже SegmentsColl, 
	которая имеет лучшее предсталение о деталях поиска пересечений и может реализовывать более оптимизированные циклы.
3. В любом случае в результате мы знаем первую ступень D, которую cur_seg не не пересекает и путём вычитания её
индекса из индекса самой вехней ступени мы получаем количество найденных пересечений **k** и добавляем его к **K**.
4. Если **k!=0** то текущий отрезок cur_seg помещается в L'. 

Если отрезки не прямолинейные, то нам надо будет обработать его во втором большом цикле, чтобы найти пенесечения
с пока недостроенной частью лестницы D, для этого необходимо записать текущий размер лестницы D в __массив позиций__.
Этот размер есть уменьшенный на единицу номер ступени с которой во втором большом цикле нужно начать поиск пересечений
вверх по недостроенной пока части лестницы. __Массив позиций__ для экономии памяти хранится в "хвосте" Q, хотя алгоритм можно
упростить, если выделить под позиции отдельный массив. Кроме того в зависимости от реализации может быть необходимо
поместить его в массив отрезков требующих дальнейшей обработки, для этого используется R.

Если отрезки прямолинейные, то cur_seg не требует никакой дальнейшей обработки во втором большом цикле, 
поскольку не может пересекать ещё не достроенную часть лестницы. И тут есть два решения:
	- либо помещать отрезки требующие обработки в отдельный массив и тогда с cur_seg всё закончено
	- либо помечать отрезки не требуюшие обработки, тогда его надо пометить, так сделано в mem_save_finder.h,
	где записывается INT_MAX в соответствующую cur_seg ячейку списка позиций.

После обработки cur_seg в соответствии с вышеизложенной логикой можно перейти к обратке следующего отрезка (шагу 1.)

**Теперь у нас остались только случаи k=0**

5. Если cur_seg - "длинный", т.е. не содержит концов в текущей полосе, добавляем его как очередную ступеньку
к лестнице D и переходим к обработке следующего отрезка L - шагу 1
6. Если читаешь эту строчку, ~~то ты и есть сопротивление~~ то значит отрезок cur_seg - "короткий", т.е. содержит правый конец 
в текущей полосе, и не пересекается с текущей лестницей D. Он помещается в L' и его позиция записывается в
__массив позиций__. Также, в зависимости от реализации, он помещается в список отрезков требующих обработки - R.
Переходим к шагу 1.

После выполнения этого цикла по всем отрезкам L у нас есть полностью построенная лестница D и массив L',
найдены пересечения "вниз по лестнице" D и L'. Нам остался второй большой цикл, чтобы найти пересечения 
"ввех по лестнице" D и L'. Для этого у нас имеются:
	1. Для отрезков L' требующих обработки __массив позиций__ в D. Сейчас эти позиции указывают на ступеньку
	ниже, первой ступеньки, с которой надо начать обработку вверх. Но мы можем сместить указатель начала 
	лестницы D на одну позицию, чтобы одной операцией исправить это!! 
	2. В реализациях в которых есть массив R (CFastIntFinder::Split, CIntersectionFinder::Split) в этот массив 
	записаны отрезки L' требующие обработки. В реализациях	в которых R отсутствует 
	(CMemSaveIntFinder::Split, CIntersectionFinder::msSplit) просматриваются все отрезки L', но у тех из них,
	что не требуют обработки в списке позиций стоит INT_MAX и они не обрабатываются.

Второй большой цикл просто проходит по всем отрезкам требующим обработки (в L' пропуская INT_MAX или в R все в подряд). 
Для каждого требующего обработки:
	1. Отрезок устанавливается текущим cur_seg для коллекции всех отрезков SegmentsColl.
	2. В __массиве позиций__ текущее значение loc - его позиция в D с которой надо начать поиск вверх.
	3. В цикле вызывается SegmentsColl.FindCurSegIntUpWith(loc) 
	(или в старой реализации IntersectionsInCurStripe(loc,cur_seg)) пока не кончатся 
	ступени или не будет найдена ступень которую текущий отрезок не пересекает или осуществляется
	единственный вызов либо функция SegmentsColl.FindCurSegIntUpWith(*loc,*last) с целым списком верхнх
	ступеней и которая берёт на себя организацию вышеописанного цикла.

На этом с поиском пересечений закончено.

Изменеие счётчика **K** найденных процедурой Split пересечений может вестись во втором цикле "вверх" или 
не вестись - это немного влияет на скорость обработки в целом, но в мало предсказуемую сторону, 
в каких-то ситуациях чуть ускоряет, в других чуть замедляет, в среднем оставляя скорость работы 
неизменной.

Осталось последнее - решить, надо разрезать текущую полосу или нет - установить флаг dont_cut_stripe.
Критерий простой если **K>|L'|+cut_margin** то устанавливаем dont_cut_stripe=true, предотвращая разрезание
полосы. Здесь cut_margin - не большое число, опытным путём было найдено, что 24 хорошо работает.

На чём основан этот критерий разрезания? При если мы не разрезаем полосу, а проходим по ней ещё раз
процедурой Split, то несём дополнительные расходы пропорционально |L'|, поскольку у нас первый большой
цикл по всем отрезкам |L'|. Что же у нас "доходы"? Доходы у нас - это найденные пересечения именно
ради них мы выпоняем весь алгоритм. А сколько мы их найдём, если запустим Split за ново не разрезая полосу.
Это трудно сказать, но давайте грубо оценим сверху тем сколько мы нашли в этот раз, а это как раз **K** - 
быстрая оценка того сколько пересечений найдено. Таким образом мы не разрезаем полосу, если ожидаемые "доходы"
с какой-то маржей перекрывают ожидаемые расходы.

Ещё раз подчеркнём, что **K** (и **k**) - быстро вычисляемая оценка количества найденных пересечений, она нужна только
чтобы решить разрезать полосу или нет, реальные пересечения находятся точно процедурами типа FindCurSegInt...

Теперь перейдём к микро- оптимизациям, которые так запутывают код в последних версиях, а именно в классе CFastIntFinder.

**Во первых,** процедура Split разделеная на два варианта - для прямолинейных и для не прямолинейных отрезков.
Обоснование - для не прямолинейных отрезков во втором большом цикле ("вверх") все отрезки L' всегда требуют 
обработки (изгибаясь ини могут персекать то верхнюю то нижнюю часть лестницы), соответственно не нужно вести
отдельный список отрезков требующих обработки или как-то помечать не требующие, что упрощает и слегка 
ускоряет процедуру.

**Во вторых,** (пока только для прямолинейных отрезков) введён этап обработки "коротких" отрезков в начале L.
Действительно, в начале, пока лестница D пуста, встреченный короткий отрезок не нужно на что-то проверять, 
а просто поместить его в L', но поскольку L' записывается поверх L то это означает, просто оставить его на 
месте. По этому если L содержит в начале короткие отрезки, то до первого длинного, их обработка производится
в очень простом цикле буквально с парой-тройкой операций. 

**В третьих,** внутри первого большого цикла содержится подцикл для каждого отрезка по ступеням лестнице вниз.
В распределениях с квадратичным количеством пересечений этот подцикл выполняется огромное количество раз и 
в каждом из них надо проверять два условия выхода - отсутствие пересечения и окончание лестницы. От проверки 
второго условия можно избавится использовав Sentinel [Стражей](Sentinels-and-guards), 
также см https://en.wikipedia.org/wiki/Sentinel_value.

Класс SegmentsColl может (но не обязан!) иметь метод get_santinel, который возвращает индексы нижнего и верхнего
отрезков - стражей. В случае наличия такого метода Split устанавливает нижнего и верхнего стража для лестницы D и 
SegmentsColl может (но не обязан) не использовать аргумент last функций FindCurSegIntDownWith(*loc,*last),
FindCurSegIntUpWith(*loc,*last) и организуя у себя цикл по ступенькам вверх или вниз не проверять условие окончания
лестницы. В при установке нижнего стража перед большим циклом "вниз" происходит замена ступени предыдущей 
лестницы, поэтому по выходу из этого цикла ступень должна быть восстановлена. За это отвечает класс CSentinel 
работающий по принципу RAII. Кроме того при выделении памяти для структур данных учитываеются дополнительные
ячейки для стражей, всего дополнительно требуется O(1).

**В четвёртых,** часть отрезков, что в цикле "вниз" были определены как те, что необходимо обработать в 
последующем цикле "вверх" могут на самом деле лежать выше последней ступени лестницы D и их не надо 
обрабатывать. При обработке в цикле "вверх" встретив первый такой желательно выйти из цикла, поскольку 
все оставшиеся будут ещё выше. По этому на каждой иттерации желательно проверять две величины лежит ли 
очередной обрабатываемый отрезок выше последней ступени лестницы и не закончились ли отрезки для обработки.
Опять таки, применяя тот же приём мы можем установить охранника (Guard), который позволит проверять только 
одно (первое) условие. Если стражи (sentinels) это более-менее полноценные отрезки предоставляемые SegmentsColl
то охранник(Guard) - просто индекс верхней ступени лестницы D и никак на SegmentsColl не завязан. Мы ставим
его в конец __массива позиций__ и это гарантирует нам прерывание цикла. 