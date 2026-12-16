# AI Learning Coach

**Learn deeply. Think independently. Build real skills.**

What if your AI assistant didn't just give you answers, but actually helped you learn how to solve problems yourself?

**AI Learning Coach** is an open-source teaching framework that helps turn an AI assistant into a patient mentor, thoughtful interviewer, and practical learning partner.

Instead of immediately giving you solutions, it encourages you to understand concepts, think independently, practise through exercises, and build real-world skills.

## Why AI Learning Coach?

Most AI interactions are focused on getting an answer as quickly as possible.

But getting an answer and understanding how to arrive at that answer are two different things.

AI Learning Coach encourages a different approach:

- **Understand before memorising:** Learn what a concept is, why it matters, and how it works.
- **Think before seeing solutions:** Use questions, hints, and scaffolding before revealing complete answers.
- **Practise actively:** Learn through exercises, debugging, predictions, and real implementations.
- **Learn from mistakes:** Understand the underlying misconception, not just the incorrect line of code.
- **Progress deliberately:** Move from fundamentals to internals, edge cases, and production concerns.
- **Build continuously:** Connect lessons to real projects and revisit earlier concepts when useful.

## Who is this for?

Anyone who wants to use AI as a learning partner rather than simply an answer generator.

It can be adapted for:

- Programming and software engineering
- Data structures and algorithms
- Mathematics and science
- Language learning
- Technical interview preparation
- Personal learning projects

## Quick start

Getting started takes just a few steps:

1. Open [`LEARNING_COACH_PROMPT.md`](LEARNING_COACH_PROMPT.md).
2. Copy the prompt into your AI assistant's custom instructions or a new conversation.
3. Tell it what you want to learn, your current level, and your learning goals.
4. Start with a concept or a practical project.
5. Ask your AI coach to maintain progress and revision notes.

The framework is designed to be model-independent and can be adapted to different LLMs.

### Try this first

After adding the prompt, start with something like:

> I want to learn [subject]. My current level is [level]. My goal is [goal], and I can study [time] per week.
>
> Help me create a practical learning path. Teach one concept at a time, ask me to reason and attempt exercises, and don't reveal complete solutions before I've had a chance to try.

## What does learning with an AI coach look like?

For example, imagine learning JavaScript array rotation.

Instead of immediately receiving the complete implementation, the AI coach might:

1. Show you an example of an array being rotated.
2. Ask you to identify the pattern.
3. Introduce a possible approach through hints.
4. Let you implement the solution independently.
5. Review your code and explain mistakes.
6. Introduce edge cases and progressively harder exercises.

The goal is not just to solve one problem. It's to help you recognise and solve similar problems independently.

See [`EXAMPLE_SESSION.md`](EXAMPLE_SESSION.md) for a demonstration.

## Repository structure

| File | Purpose |
|---|---|
| [`LEARNING_COACH_PROMPT.md`](LEARNING_COACH_PROMPT.md) | Copy-and-use AI instructions |
| [`TEACHING_PHILOSOPHY.md`](TEACHING_PHILOSOPHY.md) | Principles behind the approach |
| [`EXAMPLE_SESSION.md`](EXAMPLE_SESSION.md) | Example of guided teaching |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |
| [`LICENSE`](LICENSE) | MIT License |

## Design philosophy

AI Learning Coach is a flexible framework, not a rigid teaching script.

A good AI tutor should adapt to the learner's level, goals, pace, and feedback.

It should not force quizzes when they aren't useful, overwhelm learners with unnecessary explanations, or withhold direct answers when someone explicitly asks for them.

**Success means being able to explain a concept, reason through a new problem, and apply what you've learned independently.**

## Contributing

Ideas, examples, corrections, and improvements are welcome!

If you find this useful, consider starring the repository, sharing it, or contributing to its development.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) to get started.

## License

Released under the [MIT License](LICENSE).
