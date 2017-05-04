These rough translations are designed to aid understanding, rather than to be rigorous! In some cases the types of the Ur functions and the functions in other languages will correspond exactly; in other cases the Ur function types will be more precise and/or more general.

## module option

<table>
<tr>
<th>Ur</th>
<th>Haskell</th>
</tr>
<tr>
<td>option</td>
<td>Maybe</td>
</tr>
<tr>
<td>Some</td>
<td>Just</td>
</tr>
<tr>
<td>None</td>
<td>Nothing</td>
</tr>
<tr>
<td>eq</td>
<td>instance Eq Maybe</td>
</tr>
<tr>
<td>ord</td>
<td>instance Ord Maybe</td>
</tr>
<tr>
<td>isNone</td>
<td>isNothing</td>
</tr>
<tr>
<td>isSome</td>
<td>isJust</td>
</tr>
<tr>
<td>mp</td>
<td>fmap</td>
</tr>
<tr>
<td>bind</td>
<td>(=<<)</td>
</tr>
<tr>
<td>get</td>
<td>fromMaybe</td>
</tr>
</table>

## module top

<table>
<tr>
<th>Ur</th>
<th>Haskell</th>
</tr>
<tr>
<td>not</td>
<td>not</td>
</tr>
<tr>
<td>ex P</td>
<td>data Foo = MkFoo (forall a. P a)</td>
</tr>
<tr>
<td>ex_intro</td>
<td>MkFoo ''(see previous row)''</td>
</tr>
<tr>
<td>ex_elim</td>
<td>ex_elim (MkFoo x) f = f x ''(see previous rows)''</td>
</tr>
<tr>
<td>compose</td>
<td>(.)</td>
</tr>
<tr>
<td>show option</td>
<td>instance Show Maybe</td>
</tr>
<tr>
<td>read option</td>
<td>instance Read Maybe</td>
</tr>
<tr>
<td>map0</td>
<td>replicate n [*]</td>
</tr>
<tr>
<td>foldUR</td>
<td>foldr [*]</td>
</tr>
<tr>
<td>foldUR2</td>
<td>zipWith [*]</td>
</tr>
</table>

## module monad

<table>
<tr>
<th>Ur</th>
<th>Haskell</th>
</tr>
<tr>
<td>exec</td>
<td>sequence [*]</td>
</tr>
<tr>
<td>ignore</td>
<td>ignore x = x >> return ()</td>
</tr>
<tr>
<td>mp</td>
<td>liftM</td>
</tr>
<tr>
<td>mapR0</td>
<td>replicateM n [*]</td>
</tr>
<tr>
<td>appR</td>
<td>mapM_ [*]</td>
</tr>
<tr>
<td>foldMapR</td>
<td>mapAccumR ''(but monadic)'' [*]</td>
</tr>
<tr>
<td>appR2</td>
<td>zipWithM_ [*]</td>
</tr>
</table>

[*] Not an exact translation
