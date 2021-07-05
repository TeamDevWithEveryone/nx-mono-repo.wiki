Initial setup (first part assumes a new computer, if you already Angular projects or Nx workspace you can skip steps):

Install Git or your Git tool of preference
Git Extensions:  
http://gitextensions.github.io/

Install node LTS (do not use current, could cause issues)  
https://nodejs.org/en/download/

Install VS Code  
https://code.visualstudio.com/download

Install Yarn  
`npm install --global yarn`

Install Nx  
`npx create-nx-workspace`  
https://nx.dev/latest/angular/getting-started/intro

Install Nx CLI globally  
`npm i -g @nrwl/cli`

Set up .gitignore  
One option: https://github.com/angular/angular/blob/master/.gitignore

Add storybook  
https://nx.dev/latest/angular/storybook/overview  
`yarn add --dev @nrwl/storybook`
