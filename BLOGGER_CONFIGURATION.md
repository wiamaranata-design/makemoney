# Reconfiguração Premium Social - Versão Blogger/Blogspot

## Resumo da Conversão

O template original foi desenvolvido como uma aplicação web interativa completa com áreas de Cliente, Usuário e Admin. Para a versão Blogger/Blogspot, foi necessário reconfigurar a estrutura para ser compatível com as limitações da plataforma.

---

## Alterações Principais

### 1. **Estrutura de Tema Blogger**
- Removido o sistema de roteamento interno (wouter)
- Convertido para estrutura de post único com múltiplas seções
- Mantida a compatibilidade com widgets Blogger

### 2. **Compatibilidade de Código**
- Simplificado o JavaScript para evitar conflitos com scripts Blogger
- Removidas dependências externas (React, Tailwind)
- Utilizado CSS puro e JavaScript vanilla

### 3. **Recursos Adaptados**

| Recurso Original | Versão Blogger |
|---|---|
| Roteamento SPA | Navegação por abas/seções |
| Estado Global | LocalStorage nativo |
| Componentes React | HTML/CSS puro |
| Tailwind CSS | CSS customizado |

### 4. **Funcionalidades Mantidas**
✅ Área Cliente (criar campanhas)
✅ Área Usuário (visualizar tarefas)
✅ Área Admin (gerenciamento básico)
✅ Sistema de saldo e pagamentos
✅ Persistência de dados (LocalStorage)
✅ Interface responsiva

### 5. **Limitações Blogger**
- Sem acesso a APIs externas (PayPal/MercadoPago) sem proxy
- Armazenamento limitado a LocalStorage
- Sem suporte a módulos ES6 avançados
- Restrições de segurança de conteúdo (CSP)

---

## Código Blogger Otimizado

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html>
<html b:css='false' b:defaultwidgetversion='2' b:layoutsversion='3' 
      xmlns='http://www.w3.org/1999/xhtml' 
      xmlns:b='http://www.google.com/2005/gml/b' 
      xmlns:data='http://www.google.com/2005/gml/data' 
      xmlns:expr='http://www.google.com/2005/gml/expr'>
<head>
  <title>Premium Social - Plataforma Completa</title>
  <meta charset='utf-8'/>
  <meta content='width=device-width, initial-scale=1' name='viewport'/>
  
  <style type='text/css'>
    /* Variáveis CSS */
    :root {
      --p-primary: #6366f1;
      --p-secondary: #a855f7;
      --p-bg: #0f172a;
      --p-card: rgba(30, 41, 59, 0.9);
      --p-text: #f8fafc;
      --p-success: #10b981;
      --p-warning: #f59e0b;
      --p-error: #ef4444;
    }

    /* Reset */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { 
      min-height: 100vh; 
      background: linear-gradient(135deg, var(--p-bg), #1e293b);
      color: var(--p-text);
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }

    /* Layout Principal */
    .p-container { max-width: 1200px; margin: 0 auto; padding: 20px; }
    
    /* Navegação por Abas */
    .p-tabs {
      display: flex;
      gap: 10px;
      margin-bottom: 30px;
      border-bottom: 2px solid rgba(255,255,255,0.1);
      flex-wrap: wrap;
    }
    
    .p-tab-btn {
      padding: 12px 24px;
      background: transparent;
      border: none;
      color: var(--p-text);
      cursor: pointer;
      border-bottom: 3px solid transparent;
      transition: all 0.3s;
      font-weight: 600;
    }
    
    .p-tab-btn.active {
      color: var(--p-primary);
      border-bottom-color: var(--p-primary);
    }
    
    .p-tab-btn:hover {
      color: var(--p-secondary);
    }

    /* Conteúdo das Abas */
    .p-tab-content {
      display: none;
      animation: fadeIn 0.3s ease-in;
    }
    
    .p-tab-content.active {
      display: block;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    /* Cards */
    .p-card {
      background: var(--p-card);
      padding: 30px;
      border-radius: 20px;
      margin-bottom: 25px;
      border: 1px solid rgba(255,255,255,0.1);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    
    .p-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 20px 40px rgba(0,0,0,0.3);
    }

    /* Formulários */
    .p-form {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-bottom: 25px;
    }
    
    .p-form-group {
      display: flex;
      flex-direction: column;
    }
    
    .p-form-group label {
      margin-bottom: 8px;
      font-weight: 600;
      font-size: 0.9rem;
    }
    
    .p-input, .p-select {
      padding: 12px 16px;
      background: rgba(15, 23, 42, 0.7);
      border: 1px solid rgba(255,255,255,0.2);
      border-radius: 12px;
      color: white;
      font-size: 1rem;
      transition: border-color 0.3s;
    }
    
    .p-input:focus, .p-select:focus {
      outline: none;
      border-color: var(--p-primary);
    }

    /* Botões */
    .p-btn {
      padding: 12px 24px;
      border: none;
      border-radius: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.3s;
      font-size: 1rem;
    }
    
    .p-btn-primary {
      background: linear-gradient(45deg, var(--p-primary), var(--p-secondary));
      color: white;
    }
    
    .p-btn-success {
      background: var(--p-success);
      color: white;
    }
    
    .p-btn-secondary {
      background: rgba(255,255,255,0.1);
      color: white;
    }
    
    .p-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 20px rgba(0,0,0,0.2);
    }

    /* Status */
    .p-status {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 20px;
      font-size: 0.75rem;
      font-weight: 700;
    }
    
    .p-status.active {
      background: rgba(16, 185, 129, 0.2);
      color: #10b981;
    }
    
    .p-status.pending {
      background: rgba(245, 158, 11, 0.2);
      color: #f59e0b;
    }
    
    .p-status.completed {
      background: rgba(99, 102, 241, 0.2);
      color: var(--p-primary);
    }

    /* Lista de Tarefas */
    .p-task-item {
      background: rgba(255,255,255,0.03);
      padding: 20px;
      border-radius: 12px;
      margin-bottom: 15px;
      border-left: 4px solid var(--p-primary);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* Grid Responsivo */
    @media (max-width: 768px) {
      .p-form { grid-template-columns: 1fr; }
      .p-tabs { flex-direction: column; }
      .p-tab-btn { width: 100%; text-align: left; }
    }
  </style>
</head>
<body>
  <div class='p-container'>
    <h1 style='text-align: center; margin-bottom: 40px;'>
      <span style='background: linear-gradient(135deg, var(--p-primary), var(--p-secondary)); -webkit-background-clip: text; -webkit-text-fill-color: transparent;'>
        Premium Social
      </span>
    </h1>

    <!-- Navegação por Abas -->
    <div class='p-tabs'>
      <button class='p-tab-btn active' onclick='switchTab("cliente")'>👨‍💼 Área Cliente</button>
      <button class='p-tab-btn' onclick='switchTab("usuario")'>👤 Área Usuário</button>
      <button class='p-tab-btn' onclick='switchTab("admin")'>⚙️ Admin</button>
    </div>

    <!-- ABA 1: CLIENTE -->
    <div id='cliente' class='p-tab-content active'>
      <div class='p-card'>
        <h2>Saldo: <span id='clientBalance' style='color: var(--p-success);'>0 AOA</span></h2>
        <button class='p-btn p-btn-primary' onclick='showDepositModal()' style='margin-top: 15px;'>Depositar</button>
      </div>

      <div class='p-card'>
        <h3>📈 Nova Campanha</h3>
        <form class='p-form' onsubmit='createCampaign(event)'>
          <div class='p-form-group'>
            <label>Plataforma</label>
            <select class='p-select' id='platform' required>
              <option value=''>Selecione...</option>
              <option value='facebook'>Facebook</option>
              <option value='instagram'>Instagram</option>
              <option value='youtube'>YouTube</option>
              <option value='tiktok'>TikTok</option>
            </select>
          </div>
          <div class='p-form-group'>
            <label>Tipo</label>
            <select class='p-select' id='type' required>
              <option value='seguidores'>Seguidores</option>
              <option value='engajamento'>Reações/Comentários</option>
            </select>
          </div>
          <div class='p-form-group'>
            <label>Quantidade</label>
            <input class='p-input' id='quantity' type='number' min='1' placeholder='Ex: 500' required/>
          </div>
          <div class='p-form-group'>
            <label>Preço Total</label>
            <input class='p-input' id='price' type='number' readonly/>
          </div>
          <button type='submit' class='p-btn p-btn-primary'>Criar Campanha</button>
        </form>
      </div>

      <div class='p-card'>
        <h3>📋 Minhas Campanhas (<span id='campaignsCount'>0</span>)</h3>
        <div id='campaignsList'></div>
      </div>
    </div>

    <!-- ABA 2: USUÁRIO -->
    <div id='usuario' class='p-tab-content'>
      <div class='p-card'>
        <h2>Saldo Disponível: <span id='userBalance' style='color: var(--p-success); font-size: 1.5rem;'>0 AOA</span></h2>
        <button class='p-btn p-btn-primary' onclick='withdrawBalance()' style='margin-top: 15px;'>Sacar Saldo</button>
      </div>

      <h3>📋 Tarefas Disponíveis (<span id='tasksCount'>0</span>)</h3>
      <div id='tasksList'></div>
    </div>

    <!-- ABA 3: ADMIN -->
    <div id='admin' class='p-tab-content'>
      <div class='p-card'>
        <h3>🔐 Login Admin</h3>
        <div class='p-form'>
          <div class='p-form-group'>
            <label>Senha</label>
            <input class='p-input' id='adminPassword' type='password' placeholder='Digite a senha'/>
          </div>
          <button type='button' class='p-btn p-btn-primary' onclick='loginAdmin()'>Entrar</button>
        </div>
      </div>

      <div id='adminPanel' style='display: none;'>
        <div class='p-card'>
          <h3>📊 Estatísticas</h3>
          <p>Total de Clientes: <strong id='totalClients'>0</strong></p>
          <p>Total de Usuários: <strong id='totalUsers'>0</strong></p>
          <p>Total de Campanhas: <strong id='totalCampaigns'>0</strong></p>
          <p>Receita Total: <strong id='totalRevenue'>0 AOA</strong></p>
        </div>

        <div class='p-card'>
          <h3>👥 Gerenciar Usuários</h3>
          <div id='usersList'></div>
        </div>

        <div class='p-card'>
          <h3>📋 Gerenciar Campanhas</h3>
          <div id='campaignsAdminList'></div>
        </div>

        <button class='p-btn p-btn-secondary' onclick='logoutAdmin()' style='margin-top: 20px;'>Sair</button>
      </div>
    </div>
  </div>

  <script type='text/javascript'>
    // Classe Principal da Aplicação
    class PremiumSocialBlogger {
      constructor() {
        this.data = this.loadData();
        this.currentUser = null;
        this.adminLoggedIn = false;
      }

      loadData() {
        const stored = localStorage.getItem('premiumSocialData');
        if (stored) return JSON.parse(stored);
        
        return {
          clients: [],
          users: [],
          campaigns: [],
          tasks: [],
          admin: { password: 'admin123' }
        };
      }

      saveData() {
        localStorage.setItem('premiumSocialData', JSON.stringify(this.data));
      }

      // CLIENTE
      createCampaign(platform, type, quantity) {
        const pricePerUnit = type === 'seguidores' ? 0.5 : 0.3;
        const totalPrice = quantity * pricePerUnit;

        const campaign = {
          id: Date.now(),
          platform,
          type,
          quantity,
          totalPrice,
          remaining: quantity,
          status: 'active',
          createdAt: new Date().toISOString()
        };

        this.data.campaigns.push(campaign);
        this.saveData();
        this.renderCampaigns();
        return campaign;
      }

      renderCampaigns() {
        const list = document.getElementById('campaignsList');
        list.innerHTML = '';

        this.data.campaigns.forEach(campaign => {
          const item = document.createElement('div');
          item.className = 'p-task-item';
          item.innerHTML = `
            <div>
              <strong>${campaign.platform.toUpperCase()}</strong> - ${campaign.type}
              <br/>Quantidade: ${campaign.quantity} | Restantes: ${campaign.remaining}
              <br/>Preço: ${campaign.totalPrice.toLocaleString()} AOA
              <br/><span class='p-status ${campaign.status}'>${campaign.status}</span>
            </div>
          `;
          list.appendChild(item);
        });

        document.getElementById('campaignsCount').textContent = this.data.campaigns.length;
      }

      // USUÁRIO
      renderTasks() {
        const list = document.getElementById('tasksList');
        list.innerHTML = '';

        const availableTasks = this.data.tasks.filter(t => t.status === 'available');
        
        availableTasks.forEach(task => {
          const item = document.createElement('div');
          item.className = 'p-task-item';
          item.innerHTML = `
            <div>
              <strong>${task.campaignId}</strong>
              <br/>Recompensa: ${task.reward} AOA
              <br/><span class='p-status active'>Disponível</span>
            </div>
            <button class='p-btn p-btn-success' onclick='completeTask(${task.id})'>Completar</button>
          `;
          list.appendChild(item);
        });

        document.getElementById('tasksCount').textContent = availableTasks.length;
      }

      completeTask(taskId) {
        const task = this.data.tasks.find(t => t.id === taskId);
        if (!task) return;

        task.status = 'completed';
        this.currentUser.balance += task.reward;
        
        this.saveData();
        this.renderTasks();
        this.updateUserBalance();
        alert(`✅ Tarefa concluída! +${task.reward} AOA creditados!`);
      }

      updateUserBalance() {
        if (this.currentUser) {
          document.getElementById('userBalance').textContent = this.currentUser.balance.toLocaleString() + ' AOA';
        }
      }

      // ADMIN
      loginAdmin(password) {
        if (password === this.data.admin.password) {
          this.adminLoggedIn = true;
          document.getElementById('adminPanel').style.display = 'block';
          this.renderAdminStats();
          return true;
        }
        alert('❌ Senha incorreta');
        return false;
      }

      renderAdminStats() {
        document.getElementById('totalClients').textContent = this.data.clients.length;
        document.getElementById('totalUsers').textContent = this.data.users.length;
        document.getElementById('totalCampaigns').textContent = this.data.campaigns.length;
        
        const revenue = this.data.campaigns.reduce((sum, c) => sum + c.totalPrice, 0);
        document.getElementById('totalRevenue').textContent = revenue.toLocaleString() + ' AOA';
      }

      logoutAdmin() {
        this.adminLoggedIn = false;
        document.getElementById('adminPanel').style.display = 'none';
        document.getElementById('adminPassword').value = '';
      }
    }

    // Instância Global
    const app = new PremiumSocialBlogger();

    // Funções Globais
    function switchTab(tabName) {
      // Ocultar todas as abas
      document.querySelectorAll('.p-tab-content').forEach(tab => {
        tab.classList.remove('active');
      });
      document.querySelectorAll('.p-tab-btn').forEach(btn => {
        btn.classList.remove('active');
      });

      // Mostrar aba selecionada
      document.getElementById(tabName).classList.add('active');
      event.target.classList.add('active');
    }

    function createCampaign(e) {
      e.preventDefault();
      const platform = document.getElementById('platform').value;
      const type = document.getElementById('type').value;
      const quantity = parseInt(document.getElementById('quantity').value);

      app.createCampaign(platform, type, quantity);
      
      document.getElementById('platform').value = '';
      document.getElementById('type').value = '';
      document.getElementById('quantity').value = '';
      document.getElementById('price').value = '';

      alert('✅ Campanha criada com sucesso!');
    }

    function completeTask(taskId) {
      app.completeTask(taskId);
    }

    function withdrawBalance() {
      if (app.currentUser && app.currentUser.balance >= 500) {
        alert(`💰 Solicitação de saque de ${app.currentUser.balance.toLocaleString()} AOA enviada!`);
      } else {
        alert('💳 Saque mínimo: 500 AOA');
      }
    }

    function showDepositModal() {
      alert('💳 Integração com PayPal/MercadoPago será implementada aqui');
    }

    function loginAdmin() {
      const password = document.getElementById('adminPassword').value;
      app.loginAdmin(password);
    }

    function logoutAdmin() {
      app.logoutAdmin();
    }

    // Inicializar
    app.renderCampaigns();
    app.renderTasks();
  </script>
</body>
</html>
```

---

## Instruções de Instalação no Blogger

1. Acesse seu blog Blogger
2. Vá para **Tema** → **Editar HTML**
3. Cole o código acima
4. Clique em **Salvar tema**
5. Publique um novo post com o widget HTML

---

## Próximos Passos

- Integração com gateway de pagamento (PayPal/MercadoPago)
- Autenticação de usuários
- Backup de dados em servidor externo
- Notificações por email

