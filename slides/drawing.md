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
        class="arrowhead fragment" 
        points="200,40 160,26 160,54" 
        fill="currentColor" />
    </svg>
  </div>

  <svg>
    <line stroke="#000000" y1="45px" x1="230px" stroke-width="3px" y2="45px" x2="230px" transform=""></line>
    <line stroke="#000000" y1="39px" x1="207px" stroke-width="3px" y2="86px" x2="179px" transform=""></line>
    <line stroke="#000000" y1="37px" x1="208px" stroke-width="3px" y2="82px" x2="236px" transform=""></line>
    <line stroke="#000000" y1="84px" stroke-width="3px" x1="237px" id="line4" y2="131px" x2="209px" transform=""></line>
    <line stroke="#000000" y1="82px" stroke-width="3px" x1="238px" id="line5" y2="127px" x2="266px" transform=""></line>
    <line stroke="#000000" y1="88px" stroke-width="3px" x1="179px" id="line6" y2="135px" x2="151px" transform=""></line>
    <line stroke="#000000" y1="86px" stroke-width="3px" x1="180px" id="line7" y2="131px" x2="208px" transform=""></line>
  </svg>

<defs>
  <marker id="arrow"
          viewBox="0 0 10 10"
          refX="10" refY="5"
          markerWidth="6" markerHeight="6"
          orient="auto-start-reverse">
    <path d="M 0 0 L 10 5 L 0 10 z" />
  </marker>
</defs>

  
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
