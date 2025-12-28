<div class="myslide">
  <header class="titled">
      <h1>Safe in the Keyhive</h1>
      <h2>Document ID</h2>
  </header>

  <div class="fragment" data-fragment-index="1">
    <svg class="arrow" viewBox="0 0 220 80" width="220" height="80" aria-hidden="true">
      <path 
        class="arrowshaft" 
        d="M 20 40 L 170 40"
        pathLength="1"
        fill="none" 
        stroke="currentColor" 
        stroke-width="6" 
        stroke-linecap="round" />
      <polygon 
        class="arrowhead" 
        points="200,40 160,26 160,54" 
        fill="currentColor" />
    </svg>
  </div>
  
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
</div>
