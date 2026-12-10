# LEMU: learn stereometry by seeing it

LEMU is the student side of an edtech startup I co-founded in Georgia. Solid geometry is where many students quit maths. It isn't that the formulas are hard; it's that they can't *see* a space diagonal or a pyramid's height inside a flat textbook drawing. LEMU teaches each topic in three stages:

1. **Explainer.** A rotating 3D figure with the one quantity being taught highlighted, next to plain-language definitions.
2. **Problem.** A guided problem on that figure, step by step.
3. **Game.** A boss fight: every correct answer lands a hit and earns XP, until the boss is down.

The current topics are the box (cuboid), the square pyramid and the axioms of stereometry.

React 19 · TypeScript · React Router 7 · Tailwind 4 · Vite. No 3D library.

## The 3D without a 3D library

The figures are a few dozen lines of linear algebra in [`HeroMathViz.tsx`](src/components/HeroMathViz.tsx). Each vertex is rotated about the y-axis by the animation angle, tilted by a fixed angle about the x-axis, then perspective-projected with $p = d/(d + z + c)$ and drawn as SVG lines. Edges are sorted by depth so that hidden edges can be dashed, the way a textbook draws them. That's enough for a box and a pyramid, it renders instantly on cheap school laptops, and it keeps the figures crisp at any size.

## Structure

```
src/pages/Landing.tsx, Learn.tsx, Geometry.tsx   topic map
src/pages/stage/StageShell.tsx                    shared frame: breadcrumb, stage tabs, progress
src/pages/stage/Box*.tsx, Pyramid*.tsx            explainer / problem / game per topic
src/pages/stage/AxiomsExplainer.tsx               axioms of stereometry
src/components/                                    navbar, topic cards, badges, 3D viz
```

## Run

```bash
npm install
npm run dev
```

The login and sign-up screens are UI only, with no backend connected yet. For the teacher-side tool that generates a custom 3D visual from a sentence, see [lemu-teacher-studio](https://github.com/chichinadzesab-maker/lemu-teacher-studio).
