# 数学分析-1116~1118习题课
练习之前,让我们先回顾一下三个微分中值定理
1. 罗尔定理
$f \in C[a , b]$, $f$在$(a , b)$可导, 如果$f(a) = f(b)$, 则存在$\xi \in (a , b) \ s.t. \ f'(\xi) = 0$
2. 拉格朗日定理
$f \in C[a , b]$, $f$在$(a, b)$可导,$\exist \xi \in (a , b) \ s.t. \ f(a)-f(b) = f'(\xi)(b-a)$
3. 柯西定理
$f , g \in C[a , b]$, $f,g$在$(a,b)$可导, $\forall x \in (a , b) g'(x) \neq 0, \exist \xi \in (a , b), \frac{f(b)-f(a)}{g(b)-g(a)} = \frac{f'(\xi)}{g'(\xi)}$

> 注
> 1. 三个定理依次增强
> 2. $\xi \in (a , b)$
> 3. 罗尔定理有前提$f(a) = f(b)$,导出$f'(\xi)$
> 	 而拉格朗日定理,柯西定理则是"函数差的商" = $f'(\xi) \text{or} \frac{f'(\xi)}{g'(\xi)}$