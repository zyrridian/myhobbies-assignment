<script>
  let terminalInput = $state('');
  let terminalHistory = $state([
    { type: 'system', text: 'Tech Zone Terminal v1.0' },
    { type: 'system', text: 'Type "help" for available commands' }
  ]);
  
  // Added 'desc' field to match HTML usage
  const projects = [
    { id: 'harvest', name: 'Harvest App', desc: 'Flutter + Riverpod', icon: '►', status: 'active', progress: 40 },
    { id: 'harvest-api', name: 'Harvest API', desc: 'SpringBoot Java', icon: '■', status: 'planning', progress: 10 },
    { id: 'game', name: 'Game Dev', desc: 'Love2D', icon: '▲', status: 'planning', progress: 5 },
    { id: 'domma', name: 'Domma Website', desc: 'Nuxt3 + FastAPI ML', icon: '●', status: 'complete', progress: 100 },
    { id: 'mentalys', name: 'Mentalys App', desc: 'Kotlin', icon: '♦', status: 'complete', progress: 100 }
  ];
  
  const commands = {
    help: () => {
      return [
        { type: 'output', text: 'Available commands:' },
        { type: 'output', text: '  help     - Show this message' },
        { type: 'output', text: '  projects - List all projects' },
        { type: 'output', text: '  skills   - Show skill levels' },
        { type: 'output', text: '  code     - Generate random code snippet' },
        { type: 'output', text: '  clear    - Clear terminal' }
      ];
    },
    projects: () => {
      const lines = [{ type: 'output', text: 'Current Projects:' }];
      projects.forEach(p => {
        lines.push({ 
          type: 'output', 
          text: `  ${p.icon} ${p.name} - ${p.status} (${p.progress}%)` 
        });
      });
      return lines;
    },
    skills: () => {
      return [
        { type: 'output', text: 'Tech Skills:' },
        { type: 'output', text: '  Kotlin                █████████▒ 90%' },
        { type: 'output', text: '  Flutter               █████████▒ 90%' },
        { type: 'output', text: '  Backend (Node.js API) ████████▒▒ 85%' },
        { type: 'output', text: '  Java                  ████████▒▒ 80%' },
        { type: 'output', text: '  Game Development      ███████▒▒▒ 75%' },
        { type: 'output', text: '  Nuxt 3/Vue            ██████▒▒▒▒ 60%' }
      ];
    },
    code: () => {
      const snippets = [
        'function buildDreams() {\n  return ideas.map(i => reality(i));\n}',
        'const learn = async () => {\n  while(true) await knowledge++;\n}',
        'if (problem.solved) {\n  nextChallenge();\n} else {\n  debug();\n}',
        'class Developer {\n  constructor() {\n    this.coffee = Infinity;\n  }\n}'
      ];
      return [{ type: 'code', text: snippets[Math.floor(Math.random() * snippets.length)] }];
    },
    clear: () => {
      terminalHistory = [];
      return [];
    }
  };
  
  function handleCommand(e) {
    if (e.key === 'Enter' && terminalInput.trim()) {
      const input = terminalInput.trim();
      terminalHistory.push({ type: 'input', text: `$ ${input}` });
      
      const cmd = input.toLowerCase();
      if (commands[cmd]) {
        const output = commands[cmd]();
        terminalHistory.push(...output);
      } else {
        terminalHistory.push({ type: 'error', text: `Command not found: ${input}` });
      }
      
      terminalInput = '';
      
      // Auto scroll to bottom
      setTimeout(() => {
        const terminal = document.querySelector('.terminal-output');
        if (terminal) terminal.scrollTop = terminal.scrollHeight;
      }, 10);
    }
  }
</script>

<div class="tech-hub">
  <header class="section-header">
    <div class="pixel-box">
      <h2>[ TECH & PROGRAMMING ZONE ]</h2>
    </div>
  </header>
  
  <div class="terminal-container">
    <div class="terminal-header">
      <span class="terminal-title">▣ TERMINAL</span>
      <div class="terminal-controls">
        <span class="dot red"></span>
        <span class="dot yellow"></span>
        <span class="dot green"></span>
      </div>
    </div>
    
    <div class="terminal-output">
      {#each terminalHistory as line}
        <div class="terminal-line {line.type}">
          {#if line.type === 'code'}
            <pre>{line.text}</pre>
          {:else}
            {line.text}
          {/if}
        </div>
      {/each}
    </div>
    
    <div class="terminal-input-line">
      <span class="prompt">$</span>
      <input 
        type="text" 
        bind:value={terminalInput}
        onkeydown={handleCommand}
        placeholder="Type 'help'..."
        class="terminal-input"
        autocomplete="off"
      />
    </div>
  </div>
  
  <div class="projects-section">
    <h3>[ ACTIVE PROJECTS ]</h3>
    <div class="projects-grid">
      {#each projects as project}
        <div class="project-card" class:active={project.status === 'active'}>
          <div class="project-header">
            <span class="project-icon">{project.icon}</span>
            <div class="project-info">
              <span class="project-name">{project.name}</span>
              <span class="project-desc">{project.desc}</span>
            </div>
            <span class="project-status {project.status}">{project.status.toUpperCase()}</span>
          </div>
          
          <div class="progress-bar-container">
            <div class="progress-fill" style="width: {project.progress}%"></div>
          </div>
          <div class="progress-text">{project.progress}% Complete</div>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  .tech-hub {
    color: white;
    font-family: 'Courier New', monospace;
    max-width: 800px;
    margin: 0 auto;
    padding: 1rem;
  }
  
  .section-header {
    text-align: center;
    margin-bottom: 2rem;
  }
  
  .pixel-box {
    display: inline-block;
    background: #000;
    border: 3px solid #fff;
    padding: 1rem 2rem;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .section-header h2 {
    font-size: 1.5rem;
    margin: 0;
    color: #fff;
    letter-spacing: 0.1em;
    text-shadow: 2px 2px 0 #333;
  }
  
  /* Terminal Styles */
  .terminal-container {
    background: #000;
    border: 3px solid #fff;
    overflow: hidden;
    margin-bottom: 2rem;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .terminal-header {
    background: #fff;
    color: #000;
    padding: 0.5rem 1rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 3px solid #000;
  }
  
  .terminal-title {
    font-weight: bold;
    letter-spacing: 0.2em;
  }
  
  .terminal-controls {
    display: flex;
    gap: 6px;
  }
  
  .dot { width: 10px; height: 10px; border-radius: 50%; border: 1px solid #000; }
  .red { background: #ff5f56; }
  .yellow { background: #ffbd2e; }
  .green { background: #27c93f; }
  
  .terminal-output {
    padding: 1rem;
    height: 250px;
    overflow-y: auto;
    font-size: 0.9rem;
    background: repeating-linear-gradient(0deg, #000 0px, #000 2px, #111 2px, #111 4px);
  }
  
  .terminal-line {
    margin-bottom: 0.5rem;
    line-height: 1.5;
  }
  
  .terminal-line.system { color: #00ff41; font-weight: bold; }
  .terminal-line.input { color: #fff; opacity: 0.8; }
  .terminal-line.output { color: #ccc; }
  .terminal-line.error { color: #ff5f56; }
  .terminal-line.code { color: #e0e0e0; }
  
  .terminal-line pre {
    margin: 0;
    color: #ffd700;
    white-space: pre-wrap;
  }
  
  .terminal-input-line {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 1rem;
    border-top: 3px solid #fff;
    background: #000;
  }
  
  .prompt {
    color: #00ff41;
    font-weight: bold;
  }
  
  .terminal-input {
    flex: 1;
    background: transparent;
    border: none;
    color: #fff;
    font-family: inherit;
    outline: none;
  }
  
  /* Projects Styles */
  .projects-section h3 {
    text-align: center;
    color: #fff;
    margin-bottom: 1.5rem;
    letter-spacing: 0.2em;
    font-size: 1.1rem;
  }
  
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }
  
  .project-card {
    background: #000;
    border: 2px solid #333;
    padding: 1.5rem;
    transition: all 0.2s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.05);
  }
  
  .project-card.active {
    border: 2px solid #fff;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .project-card:hover {
    transform: translate(-2px, -2px);
    box-shadow: 8px 8px 0 rgba(255,255,255,0.1);
    background: #0a0a0a;
  }
  
  .project-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1rem;
  }
  
  .project-icon {
    font-size: 1.5rem;
    color: #fff;
  }
  
  .project-info {
    flex: 1;
  }
  
  .project-name {
    display: block;
    font-size: 1rem;
    font-weight: bold;
    color: #fff;
  }
  
  .project-desc {
    font-size: 0.8rem;
    color: #888;
  }
  
  .project-status {
    font-size: 0.65rem;
    padding: 0.25rem 0.5rem;
    text-transform: uppercase;
    font-weight: bold;
    letter-spacing: 0.1em;
    border: 1px solid #fff;
  }
  
  .project-status.active { background: #fff; color: #000; }
  .project-status.planning { background: #333; color: #fff; border-color: #666; }
  .project-status.complete { background: #00ff41; color: #000; border-color: #00ff41; }
  
  .progress-bar-container {
    height: 12px;
    background: #222;
    border: 2px solid #fff;
    margin-bottom: 0.5rem;
    position: relative;
  }
  
  .progress-fill {
    height: 100%;
    background: #fff;
    transition: width 0.5s ease;
  }
  
  .progress-text {
    text-align: right;
    font-size: 0.8rem;
    color: #888;
    font-family: monospace;
  }
  
  @media (max-width: 768px) {
    .projects-grid {
      grid-template-columns: 1fr;
    }
  }
</style>