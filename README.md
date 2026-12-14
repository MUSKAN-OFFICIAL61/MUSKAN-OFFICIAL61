<div align="ce<svg width="1000" height="320" viewBox="0 0 1000 320"
     xmlns="http://www.w3.org/2000/svg">

<defs>

    <linearGradient id="background" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#050B08"/>
        <stop offset="100%" stop-color="#0B1710"/>
    </linearGradient>

    <linearGradient id="scan" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stop-color="#00FF9C" stop-opacity="0"/>
        <stop offset="50%" stop-color="#00FF9C"/>
        <stop offset="100%" stop-color="#00FF9C" stop-opacity="0"/>
    </linearGradient>

    <filter id="glow">
        <feGaussianBlur stdDeviation="5" result="blur"/>
        <feMerge>
            <feMergeNode in="blur"/>
            <feMergeNode in="SourceGraphic"/>
        </feMerge>
    </filter>

</defs>

<!-- BACKGROUND -->

<rect width="1000" height="320" fill="url(#background)"/>

<!-- GRID -->

<g stroke="#00FF9C" stroke-opacity="0.07">

    <path d="M0 80 H1000"/>
    <path d="M0 160 H1000"/>
    <path d="M0 240 H1000"/>

    <path d="M200 0 V320"/>
    <path d="M400 0 V320"/>
    <path d="M600 0 V320"/>
    <path d="M800 0 V320"/>

</g>

<!-- ANIMATED SCAN LINE -->

<rect x="0" y="-10" width="1000" height="3"
      fill="url(#scan)" filter="url(#glow)">

    <animate
        attributeName="y"
        values="-10;330;-10"
        dur="5s"
        repeatCount="indefinite"/>

</rect>

<!-- TOP LABEL -->

<text x="500" y="65"
      text-anchor="middle"
      fill="#00FF9C"
      font-size="13"
      letter-spacing="6"
      font-family="monospace">

    DEVELOPER PORTFOLIO

</text>

<!-- NAME -->

<text x="500" y="165"
      text-anchor="middle"
      fill="#FFFFFF"
      font-size="75"
      font-weight="bold"
      letter-spacing="12"
      font-family="Arial">

    MUSKAN

</text>

<!-- GREEN UNDERLINE -->

<rect x="370" y="190" width="260" height="2"
      fill="#00FF9C" filter="url(#glow)"/>

<!-- ROLE -->

<text x="500" y="230"
      text-anchor="middle"
      fill="#C5D5CB"
      font-size="16"
      letter-spacing="3"
      font-family="monospace">

    COMPUTER SCIENCE  |  DEVELOPER

</text>

<!-- FOOTER -->

<text x="500" y="285"
      text-anchor="middle"
      fill="#00FF9C"
      font-size="11"
      letter-spacing="4"
      font-family="monospace">

    BUILDING  •  LEARNING  •  EVOLVING

</text>

</svg>nter">

<img src="assets/hero.svg" width="100%"/>

<br/>

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=17&duration=3000&pause=1000&color=00FF9C&center=true&vCenter=true&width=600&lines=Computer+Science+Engineering+Student;Developer+%7C+Problem+Solver;Turning+Ideas+Into+Reality" />

</div>
