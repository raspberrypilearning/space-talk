## Nano يبدل المظاهر

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">

ستجعل Nano يعبر عن مشاعره عن طريق تبديل مظهره **الهيئة**.

الكائنات تمتلك **المظاهر** لتغيير الطريقة التي تظهر بها. عادةً ما تكون صورًا مختلفة قليلاً لنفس الشخصية. لتحريك كائن ما، يمكنك تغيير مظهره.

</div>
<div>

![كائن النانو بأذرع مفتوحة](images/nano-b-demo.png){:width="300px"}

</div>
</div>

--- task ---

أضف الكائن **Nano** إلى مشروعك من فئة **عالم الخيال**.

![أيقونة "اختيار كائن".](images/choose-sprite-menu.png)

--- /task ---

--- task ---

تأكد من تحديد الكائن **Nano** في قائمة الكائن أسفل المنصة.

![قائمة الكائن، مع أطار أزرق حول الكائن Nano لإظهار أنه تم أختيار Nano.](images/nano-selected.png)

انقر على علامة التبويب **Code** (البرمجة) وأضف نصاً برمجياً لجعل كائن **Nano** يغير مظهره باستخدام `switch costume to`{:class="block3looks"} (تغيير المظهر إلى) و `wait`{:class="block3control"} (انتظار). استخدم القائمة المنسدلة للتبديل بين `nano-b`{:class="block3looks"} و `nano-a`{:class="block3looks"}:

![الكائن Nano.](images/nano-sprite.png)

```blocks3
when this sprite clicked // عندما يتم النقر فوق Nano
switch costume to [nano-b v] // Nano يتحدث
say [شكرا!] for [2] seconds // جرب 1 بدلاً من 2
switch costume to [nano-a v] // Nano يبتسم
```
--- /task ---

**نصيحة:** جميع الكتل البرمجية مميزة بالألوان، لذلك ستجد كتلة`غير المظهر الى `في قائمة الكتل`الهيئة`{:class="block3looks"} وستجد كتلة `انتظر` في قائمة الكتل`التحكم`{:class="block3control"} blocks menu.

--- task ---

**اختبار:** انقر فوق **Nano** sprite على المنصة وتأكد من أن مظهر Nano قد تغير.

--- /task ---
