<header class="titled">
    <h1>Life in the Keyhive</h1>
    <h2><em><b>End-to-End Encryption</b></em></h2>
</header>

<!--
<p class="fragment custom blur">This is a paragraph on slide 1.</p>
<p>This is a paragraph on slide 1.</p>
<p class="fragment custom blur">This is a paragraph on slide 1.</p>
<span class="fragment fade-in" data-fragment-index="2">
  <span class="later-out fragment fade-out" data-fragment-index="4">
    A: I appear early, disappear later.
  </span>
</span>
<p class="fragment in-then-out" data-fragment-index="1">
  A: Hello for a while.
</p>

<p class="fragment" data-fragment-index="1">B: stuff</p>
<p class="fragment" data-fragment-index="3">C: more stuff</p>

<p class="fragment km-in-up">First point</p>
<p class="fragment km-in-left">Second point</p>
<p class="fragment km-in-pop">Third point</p>

```rust
#[derive(Debug, Clone)]
pub struct Msg(String)
``` -->

<!--svg
  class="fragment arrow arrow-in"
  data-fragment-index="2"
  width="120"
  height="60"
  viewBox="0 0 120 60">
  <path
    d="M5 30 H95 L80 15 M95 30 L80 45"
    fill="none"
    stroke="currentColor"
    stroke-width="4"
    stroke-linecap="round"
    stroke-linejoin="round"
  />
</svg-->

<p>h1 </p>

<!--svg class="fragment arrow draw" viewBox="0 0 120 60" width="120" height="60">
  <path
    d="M5 30 H95 L80 15 M95 30 L80 45"
    pathLength="1"
    fill="none"
    stroke="currentColor"
    stroke-width="4"
    stroke-linecap="round"
    stroke-linejoin="round"
  />
</svg-->
<svg class="fragment arrow draw" viewBox="0 0 220 80" class="arrow" aria-hidden="true">
  <!-- shaft -->
  <path class="shaft" d="M 20 40 L 170 40" />

  <!-- triangle head -->
  <polygon class="head" points="170,40 140,26 140,54" />
</svg>




<pre><code class="language-rust"
  data-line-numbers="1|2|3-4|6"
  data-fragment-index="0">
fn main() {
    let x = 40;
    let y = 2;
    let z = x + y;

    println!("{z}");
}
</code></pre>

<p class="fragment" data-fragment-index="1">
  Entry point
</p>
<p class="fragment" data-fragment-index="2">
  Bind inputs
</p>
<p class="fragment" data-fragment-index="3">
  Compute result
</p>
<p class="fragment" data-fragment-index="4">
  Side effect
</p>
<ul class="bullets">
  <li>First point</li>

  <li class="target">
    <span class="target-content">Second point (the one we’ll point at)</span>

    <!-- Arrow overlay -->
<svg class="fragment arrow45 draw" data-fragment-index="2" viewBox="0 0 200 60" width="160" height="48" aria-hidden="true">
  <defs>
    <linearGradient id="arrow-grad-2" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#8be9fd"/>
      <stop offset="100%" stop-color="#ff79c6"/>
    </linearGradient>
  </defs>
  <path
    d="M5 30 H185 L170 15 M185 30 L170 45"
    pathLength="1"
    fill="none"
    stroke="url(#arrow-grad-2)"
    stroke-width="6"
    stroke-linecap="round"
    stroke-linejoin="round"
  />
</svg>
  </li>

  <li>Third point</li>
</ul>
