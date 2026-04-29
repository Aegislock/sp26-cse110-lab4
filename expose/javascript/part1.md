1. values added:  20
2. final result:  20
3. We should not use var because it lacks scope. As we can see, result can be accessed from anywhere, not just inside our if-block.
4. values added: 20
5. error. This is because we used let this time, which has scope local to the if-block.
6. error. This is because we cannot reassign a value to result since it is const.
7. error. This is because result is not in the scope where we can accesss it outside of the control block.


