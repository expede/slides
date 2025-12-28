# Document Title

<svg class="arrow" viewBox="0 0 220 80" width="220" height="80" aria-hidden="true">
  <!-- shaft draws -->
  <path class="shaft" d="M 20 40 L 170 40"
        fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/>

  <!-- filled triangle pops/scales in -->
  <polygon class="head" points="170,40 140,26 140,54" fill="currentColor"/>
</svg>


<div class="mermaid">
  <pre>
    %%{init: {'theme': 'light', 'themeVariables': { 'darkMode': false }}}%%
    flowchart TD
      A[Start] --> B{Is it?};
      B -- Yes --> C[OK];
      C --> D[Rethink];
      D --> B;
      B -- No ----> E[End];
  </pre>
</div>
