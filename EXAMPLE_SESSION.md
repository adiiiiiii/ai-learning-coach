# Example: Guided Learning in Practice

This short example shows the intended interaction style. It is illustrative, not a script the assistant must follow word for word.

## Topic: JavaScript array rotation

**Coach:** We want to rotate an array to the right by `k` positions. For example, `[1, 2, 3, 4, 5]` rotated right by `2` becomes `[4, 5, 1, 2, 3]`.

Before coding, what do you notice about where the last two elements end up?

**Learner:** They move to the front.

**Coach:** Exactly. One useful pattern is reversal. We can reverse the whole array, then reverse the two sections. Let's reason through it first.

Starting with:

```js
[1, 2, 3, 4, 5]
```

Reverse everything:

```js
[5, 4, 3, 2, 1]
```

Now the first two values are in the right place, but each section is backwards. What two ranges would you reverse next?

**Learner:** Indices `0–1` and `2–4`.

**Coach:** Correct. That gives the target array. Before implementing, one edge case: what if `k` is larger than the array length? What should we do with `k`?

**Learner:** Use modulo: `k % arr.length`.

**Coach:** Right. Modulo reduces the number of rotations to the equivalent range. Now try implementing the three reversals yourself. Pay attention to your swap boundaries. I'll review your attempt rather than paste the full solution.

## What this example demonstrates

- The coach starts with a concrete example.
- The learner reasons before seeing an implementation.
- The coach reveals the pattern in small steps.
- An edge case is introduced at the right moment.
- The learner writes the code and receives feedback.
