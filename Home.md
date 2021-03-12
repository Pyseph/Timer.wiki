# Timer API
---
### _[StateEnums]_ [Timer]():GetEnums()
Returns all of the ``StateEnum``s used for comparing the state of a ``TimerObject``.
The current states are as follow:
* ``Running`` - When the ``TimerObject`` is active and running.
* ``Paused`` - When the ``TimerObject`` is paused, I.e in a suspended state. This is the starting state.
* ``Finished`` - Only used in ``:On[State]`` method. Describes that the ``TimerObject`` has just finished running.
* ``Stopped`` - When the ``TimerObject`` was manually stopped through a script.
* ``Dead`` - When the ``TimerObject`` has finished running.
* ``Died`` - Alias for ``Dead``.

### _[TimerObject]()_ [Timer]().new(number Lifetime)
Creates a new ``TimerObject``, with Lifetime being the initial lifetime of the ``TimerObject``.

---

# TimerObject API
### [TimerObject]():Start()
Starts playing the ``TimerObject``.

### _[number Length]_ [TimerObject]():GetLength()
Returns how long the ``TimerObject`` is running for.

### _[number Remaining]_ [TimerObject]():GetRemaining()
Returns how long until the ``TimerObject`` will finish.

### _[Enum StateEnum]_ [TimerObject]():GetState()
Returns what state the ``TimerObject`` is currently in.

### _[boolean IsPaused]_ [TimerObject]():IsPaused()
Returns whether the ``TimerObject`` is currently running.

### [TimerObject]():Wait()
Yields the thread this was called from until the ``TimerObject`` stops running.
Returns it's state and the time it yielded for in total.

### [TimerObject]():Pause()
Pauses the ``TimerObject``.

### [TimerObject]():Resume()
Resumes the ``TimerObject``. Throws an error if the ``TimerObject``'s state is not ``Paused``.

### [TimerObject]():Stop()
Prematurely cancels the ``TimerObject`` before it finishes running.

### _[Enum StateEnum, number TotalYieldTime]_ [TimerObject]():On[State](function Callback)
Calls ``Callback`` when the ``TimerObject``'s state is changed to ``[State]``.
Returns the ``TimerObject``'s current state and how long it took to run in total.