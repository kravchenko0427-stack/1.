# 1.<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>💰 Финансовый помощник</title>
    <!-- Chart.js для графиков -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        :root {
            --income: #2ecc71;
            --income-light: #d4efdf;
            --expense: #e74c3c;
            --expense-light: #fadbd8;
            --bg: #f4f7fc;
            --card: #ffffff;
            --text: #1e293b;
            --text-secondary: #64748b;
            --border: #e2e8f0;
            --radius: 16px;
            --shadow: 0 8px 24px rgba(0,0,0,0.04);
            --accent: #6366f1;
            --accent-light: #eef2ff;
            --transition: 0.2s ease;
        }

        * { margin:0; padding:0; box-sizing:border-box; }

        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.5;
            padding: 24px 16px;
            display: flex;
            justify-content: center;
            min-height: 100vh;
        }

        .app {
            width: 100%;
            max-width: 800px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        /* Header */
        .header {
            text-align: center;
        }
        .header h1 {
            font-size: 2rem;
            font-weight: 700;
            background: linear-gradient(135deg, #0f172a, #334155);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        /* Баланс-карточка */
        .balance-card {
            background: var(--card);
            border-radius: var(--radius);
            padding: 20px 24px;
            box-shadow: var(--shadow);
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
            gap: 12px;
            border: 1px solid var(--border);
        }
        .bal-item {
            text-align: center;
            flex: 1 1 80px;
        }
        .bal-label {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            color: var(--text-secondary);
            margin-bottom: 4px;
        }
        .bal-value {
            font-weight: 700;
            font-size: 1.5rem;
        }
        .income-color { color: var(--income); }
        .expense-color { color: var(--expense); }

        /* Табы */
        .tabs {
            display: flex;
            background: var(--card);
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            border: 1px solid var(--border);
        }
        .tab-btn {
            flex: 1;
            padding: 12px 8px;
            background: transparent;
            border: none;
            font-weight: 600;
            font-size: 0.9rem;
            color: var(--text-secondary);
            cursor: pointer;
            transition: var(--transition);
            border-bottom: 3px solid transparent;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 4px;
        }
        .tab-btn.active {
            color: var(--accent);
            background: var(--accent-light);
            border-bottom-color: var(--accent);
        }
        .tab-btn:hover:not(.active) {
            background: #f8fafc;
        }

        /* Панели */
        .panel {
            display: none;
            flex-direction: column;
            gap: 20px;
        }
        .panel.active {
            display: flex;
        }

        .card {
            background: var(--card);
            border-radius: var(--radius);
            padding: 20px;
            box-shadow: var(--shadow);
            border: 1px solid var(--border);
        }

        /* Быстрые действия */
        .quick-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 12px;
        }
        .chip {
            background: #f1f5f9;
            border-radius: 20px;
            padding: 6px 14px;
            font-size: 0.85rem;
            font-weight: 500;
            cursor: pointer;
            transition: var(--transition);
            border: 1px solid var(--border);
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .chip.income-chip { background: var(--income-light); border-color: var(--income); }
        .chip.expense-chip { background: var(--expense-light); border-color: var(--expense); }
        .chip:hover { transform: translateY(-2px); box-shadow: 0 4px 8px rgba(0,0,0,0.05); }

        .form-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            align-items: flex-end;
        }
        .form-group {
            display: flex;
            flex-direction: column;
            gap: 4px;
        }
        .form-group label {
            font-size: 0.75rem;
            font-weight: 600;
            color: var(--text-secondary);
            text-transform: uppercase;
        }
        input, select, button {
            font-family: inherit;
            font-size: 0.9rem;
            padding: 10px 12px;
            border: 1px solid var(--border);
            border-radius: 10px;
            background: white;
            transition: var(--transition);
        }
        input:focus, select:focus {
            outline: none;
            border-color: var(--accent);
            box-shadow: 0 0 0 3px rgba(99,102,241,0.2);
        }
        button {
            cursor: pointer;
            background: #f1f5f9;
            font-weight: 500;
            border: none;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 4px;
            white-space: nowrap;
        }
        button.primary {
            background: var(--accent);
            color: white;
        }
        button.primary:hover { background: #4f46e5; }
        button.success { background: var(--income); color: white; }
        button.danger { background: var(--expense); color: white; }
        button.small { padding: 6px 12px; font-size: 0.8rem; }

        .transactions-list {
            max-height: 400px;
            overflow-y: auto;
        }
        .transaction-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 16px;
            border-bottom: 1px solid var(--border);
            gap: 8px;
            transition: background 0.2s;
        }
        .transaction-item:hover { background: #fafafa; }
        .transaction-info {
            display: flex;
            flex-direction: column;
            gap: 2px;
        }
        .transaction-category {
            font-size: 0.8rem;
            color: var(--text-secondary);
        }
        .transaction-amount {
            font-weight: 700;
            font-size: 1.05rem;
        }
        .income-amount { color: var(--income); }
        .expense-amount { color: var(--expense); }
        .transaction-actions {
            display: flex;
            gap: 4px;
        }

        .filter-bar {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            align-items: center;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.3);
            backdrop-filter: blur(4px);
            align-items: center;
            justify-content: center;
            z-index: 100;
        }
        .modal.active { display: flex; }
        .modal-content {
            background: white;
            border-radius: var(--radius);
            padding: 24px;
            max-width: 400px;
            width: 90%;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            animation: modalPop 0.2s ease;
        }
        @keyframes modalPop { from { transform: scale(0.9); opacity: 0; } to { transform: scale(1); opacity: 1; } }

        .stat-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 12px;
        }
        canvas { max-height: 250px; }

        .advice-box {
            background: #fffbeb;
            border-left: 4px solid #f59e0b;
            padding: 12px 16px;
            border-radius: 8px;
            margin-top: 8px;
        }

        .hidden { display: none !important; }
        .text-muted { color: var(--text-secondary); font-style: italic; }
        .mt-2 { margin-top: 12px; }

        @media (max-width: 500px) {
            .form-grid { flex-direction: column; }
            .tab-btn { font-size: 0.75rem; padding: 10px 4px; }
        }
    </style>
</head>
<body>
<div class="app">
    <div class="header">
        <h1>💰 Финансовый помощник</h1>
    </div>

    <!-- Баланс -->
    <div class="balance-card" id="balanceBlock">
        <div class="bal-item"><div class="bal-label">Доходы</div><div class="bal-value income-color" id="totalIncome">0 ₽</div></div>
        <div class="bal-item"><div class="bal-label">Расходы</div><div class="bal-value expense-color" id="totalExpense">0 ₽</div></div>
        <div class="bal-item"><div class="bal-label">Баланс</div><div class="bal-value" id="totalBalance">0 ₽</div></div>
    </div>

    <!-- Навигация -->
    <div class="tabs" id="tabNav">
        <button class="tab-btn active" data-tab="main">📋 Главная</button>
        <button class="tab-btn" data-tab="archive">📦 Архив</button>
        <button class="tab-btn" data-tab="stats">📊 Статистика</button>
        <button class="tab-btn" data-tab="categories">⚙️ Категории</button>
    </div>

    <!-- ========== ГЛАВНАЯ ========== -->
    <div class="panel active" id="panel-main">
        <!-- Быстрые действия -->
        <div class="card">
            <h3 style="margin-bottom: 10px;">⚡ Быстрые действия</h3>
            <div class="quick-actions" id="quickIncomeChips"></div>
            <div class="quick-actions" id="quickExpenseChips"></div>
        </div>

        <!-- Форма добавления / редактирования -->
        <div class="card">
            <form id="transactionForm" autocomplete="off">
                <input type="hidden" id="editId" value="">
                <div style="display:flex; gap:12px; margin-bottom:12px;">
                    <button type="button" class="type-btn active income-btn" data-type="income">Доход</button>
                    <button type="button" class="type-btn expense-btn" data-type="expense">Расход</button>
                </div>
                <div class="form-grid">
                    <div class="form-group" style="flex:2;">
                        <label>Категория</label>
                        <div style="display:flex; gap:4px;">
                            <select id="categorySelect" required style="flex:1;"></select>
                            <button type="button" id="addCategoryBtn" class="small" title="Добавить категорию">+</button>
                        </div>
                    </div>
                    <div class="form-group" style="flex:1;">
                        <label>Сумма</label>
                        <input type="number" id="amountInput" placeholder="0" min="0.01" step="0.01" required>
                    </div>
                    <div class="form-group" style="flex:2;">
                        <label>Описание</label>
                        <input type="text" id="descInput" placeholder="Необязательно">
                    </div>
                    <div class="form-group" style="flex:1;">
                        <label>Дата</label>
                        <input type="date" id="dateInput" required>
                    </div>
                </div>
                <div class="mt-2" style="display:flex; gap:8px; align-items:center;">
                    <button type="submit" class="primary" id="submitBtn">Добавить</button>
                    <button type="button" id="cancelEditBtn" class="hidden">Отмена</button>
                </div>
            </form>
        </div>

        <!-- Список транзакций -->
        <div class="card">
            <div class="filter-bar">
                <h3 style="margin-right:auto;">📋 Операции</h3>
                <select id="filterType" class="small">
                    <option value="all">Все</option>
                    <option value="income">Доходы</option>
                    <option value="expense">Расходы</option>
                </select>
                <input type="text" id="searchInput" placeholder="Поиск..." class="small" style="width:140px;">
            </div>
            <div id="transactionsContainer" class="transactions-list mt-2">
                <p class="text-muted">Нет записей</p>
            </div>
        </div>
    </div>

    <!-- ========== АРХИВ ========== -->
    <div class="panel" id="panel-archive">
        <div class="card">
            <h3>📦 Архив записей</h3>
            <div id="archiveContainer" class="transactions-list mt-2">
                <p class="text-muted">Архив пуст</p>
            </div>
        </div>
    </div>

    <!-- ========== СТАТИСТИКА ========== -->
    <div class="panel" id="panel-stats">
        <div class="card">
            <h3>📊 Аналитика за период</h3>
            <select id="statsPeriod" class="small mt-2">
                <option value="7">Последние 7 дней</option>
                <option value="30" selected>Последние 30 дней</option>
                <option value="365">Последний год</option>
            </select>
        </div>
        <div class="card">
            <h4>Расходы по категориям</h4>
            <canvas id="expenseChart" height="150"></canvas>
        </div>
        <div class="card">
            <h4>Динамика доходов и расходов</h4>
            <canvas id="trendChart" height="150"></canvas>
        </div>
        <div class="card" id="adviceContainer"></div>
    </div>

    <!-- ========== КАТЕГОРИИ ========== -->
    <div class="panel" id="panel-categories">
        <div class="card">
            <h3>⚙️ Управление категориями</h3>
            <div style="display:flex; gap:20px; flex-wrap:wrap;">
                <div style="flex:1;">
                    <h4>Доходы</h4>
                    <ul id="incomeCatList" style="list-style:none; padding:0;"></ul>
                    <button class="small success mt-2" id="addIncomeCatBtn">+ Добавить</button>
                </div>
                <div style="flex:1;">
                    <h4>Расходы</h4>
                    <ul id="expenseCatList" style="list-style:none; padding:0;"></ul>
                    <button class="small danger mt-2" id="addExpenseCatBtn">+ Добавить</button>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- Модальное окно быстрого добавления -->
<div class="modal" id="quickModal">
    <div class="modal-content">
        <h3 id="quickModalTitle">Быстрое добавление</h3>
        <div class="form-group mt-2">
            <label>Сумма</label>
            <input type="number" id="quickAmount" placeholder="0" min="0.01" step="0.01" required>
        </div>
        <div class="form-group mt-2">
            <label>Описание (необязательно)</label>
            <input type="text" id="quickDesc">
        </div>
        <div style="display:flex; gap:8px; margin-top:16px; justify-content:flex-end;">
            <button id="quickCancel">Отмена</button>
            <button id="quickSubmit" class="primary">Добавить</button>
        </div>
    </div>
</div>

<script>
    (function() {
        // ---------- Хранилище ----------
        const STORAGE = {
            transactions: 'fin_transactions_v2',
            incomeCats: 'fin_income_cats_v2',
            expenseCats: 'fin_expense_cats_v2'
        };

        const DEFAULTS = {
            incomeCats: ['Зарплата', 'Фриланс', 'Подарок', 'Проценты', 'Другое'],
            expenseCats: ['Продукты', 'Транспорт', 'Жильё', 'Развлечения', 'Кафе', 'Здоровье', 'Одежда', 'Другое']
        };

        function load(key, fallback) {
            try { const d = localStorage.getItem(key); return d ? JSON.parse(d) : fallback; }
            catch { return fallback; }
        }
        function save(key, val) { localStorage.setItem(key, JSON.stringify(val)); }

        let transactions = load(STORAGE.transactions, []);
        let incomeCategories = load(STORAGE.incomeCats, DEFAULTS.incomeCats);
        let expenseCategories = load(STORAGE.expenseCats, DEFAULTS.expenseCats);

        // Убедимся, что у всех транзакций есть поле archived
        transactions = transactions.map(t => ({...t, archived: t.archived || false}));

        // Текущий тип и ID редактирования
        let currentType = 'income';
        let editId = null;
        let quickTarget = null; // {type, category}

        // DOM
        const tabBtns = document.querySelectorAll('.tab-btn');
        const panels = {
            main: document.getElementById('panel-main'),
            archive: document.getElementById('panel-archive'),
            stats: document.getElementById('panel-stats'),
            categories: document.getElementById('panel-categories')
        };
        const balanceEls = {
            income: document.getElementById('totalIncome'),
            expense: document.getElementById('totalExpense'),
            balance: document.getElementById('totalBalance')
        };
        const form = document.getElementById('transactionForm');
        const typeBtns = document.querySelectorAll('.type-btn');
        const categorySelect = document.getElementById('categorySelect');
        const amountInput = document.getElementById('amountInput');
        const descInput = document.getElementById('descInput');
        const dateInput = document.getElementById('dateInput');
        const editIdInput = document.getElementById('editId');
        const submitBtn = document.getElementById('submitBtn');
        const cancelEditBtn = document.getElementById('cancelEditBtn');
        const addCategoryBtn = document.getElementById('addCategoryBtn');
        const transactionsContainer = document.getElementById('transactionsContainer');
        const archiveContainer = document.getElementById('archiveContainer');
        const filterType = document.getElementById('filterType');
        const searchInput = document.getElementById('searchInput');

        // Дата сегодня
        dateInput.value = new Date().toISOString().split('T')[0];

        // Утилиты
        const formatCurrency = v => v.toLocaleString('ru-RU', {minimumFractionDigits:2, maximumFractionDigits:2}) + ' ₽';
        const getCategories = () => currentType === 'income' ? incomeCategories : expenseCategories;

        function populateCategorySelect() {
            const cats = getCategories();
            categorySelect.innerHTML = '';
            cats.forEach(c => {
                const opt = document.createElement('option');
                opt.value = c; opt.textContent = c;
                categorySelect.appendChild(opt);
            });
            if (!cats.includes(categorySelect.value)) categorySelect.value = cats[0] || '';
        }

        function updateBalance() {
            const inc = transactions.filter(t => t.type==='income' && !t.archived).reduce((s,t)=>s+t.amount,0);
            const exp = transactions.filter(t => t.type==='expense' && !t.archived).reduce((s,t)=>s+t.amount,0);
            balanceEls.income.textContent = formatCurrency(inc);
            balanceEls.expense.textContent = formatCurrency(exp);
            balanceEls.balance.textContent = formatCurrency(inc-exp);
            balanceEls.balance.style.color = (inc-exp) >=0 ? '#1e293b' : 'var(--expense)';
        }

        function renderTransactions() {
            const filterVal = filterType.value;
            const search = searchInput.value.toLowerCase();
            let filtered = transactions.filter(t => !t.archived);
            if (filterVal !== 'all') filtered = filtered.filter(t => t.type === filterVal);
            if (search) filtered = filtered.filter(t => 
                t.category.toLowerCase().includes(search) || (t.description||'').toLowerCase().includes(search)
            );
            filtered.sort((a,b)=> new Date(b.date) - new Date(a.date));
            if (filtered.length===0) {
                transactionsContainer.innerHTML = '<p class="text-muted">Нет подходящих записей</p>';
                return;
            }
            transactionsContainer.innerHTML = filtered.map(t => `
                <div class="transaction-item">
                    <div class="transaction-info">
                        <strong>${t.category}</strong>
                        <span class="transaction-category">${t.description||'—'} · ${new Date(t.date).toLocaleDateString('ru-RU')}</span>
                    </div>
                    <div style="display:flex; align-items:center; gap:8px;">
                        <span class="transaction-amount ${t.type==='income'?'income-amount':'expense-amount'}">
                            ${t.type==='income'?'+':'−'} ${formatCurrency(t.amount)}
                        </span>
                        <div class="transaction-actions">
                            <button class="small edit-btn" data-id="${t.id}">✏️</button>
                            <button class="small archive-btn" data-id="${t.id}">📦</button>
                            <button class="small danger delete-btn" data-id="${t.id}">🗑️</button>
                        </div>
                    </div>
                </div>
            `).join('');
            // Обработчики
            document.querySelectorAll('.edit-btn').forEach(b => b.onclick = () => startEdit(b.dataset.id));
            document.querySelectorAll('.archive-btn').forEach(b => b.onclick = () => toggleArchive(b.dataset.id, true));
            document.querySelectorAll('.delete-btn').forEach(b => b.onclick = () => deleteTransaction(b.dataset.id));
        }

        function renderArchive() {
            const archived = transactions.filter(t => t.archived).sort((a,b)=> new Date(b.date)-new Date(a.date));
            if (archived.length===0) {
                archiveContainer.innerHTML = '<p class="text-muted">Архив пуст</p>';
                return;
            }
            archiveContainer.innerHTML = archived.map(t => `
                <div class="transaction-item">
                    <div class="transaction-info">
                        <strong>${t.category}</strong>
                        <span class="transaction-category">${t.description||'—'} · ${new Date(t.date).toLocaleDateString('ru-RU')}</span>
                    </div>
                    <div style="display:flex; align-items:center; gap:8px;">
                        <span class="transaction-amount ${t.type==='income'?'income-amount':'expense-amount'}">
                            ${t.type==='income'?'+':'−'} ${formatCurrency(t.amount)}
                        </span>
                        <div class="transaction-actions">
                            <button class="small restore-btn" data-id="${t.id}">↩️</button>
                            <button class="small danger delete-btn" data-id="${t.id}">🗑️</button>
                        </div>
                    </div>
                </div>
            `).join('');
            document.querySelectorAll('.restore-btn').forEach(b => b.onclick = () => toggleArchive(b.dataset.id, false));
            document.querySelectorAll('#archiveContainer .delete-btn').forEach(b => b.onclick = () => deleteTransaction(b.dataset.id));
        }

        function toggleArchive(id, archive) {
            const idx = transactions.findIndex(t => t.id == id);
            if (idx!==-1) {
                transactions[idx].archived = archive;
                save(STORAGE.transactions, transactions);
                updateAll();
            }
        }

        function deleteTransaction(id) {
            if (!confirm('Удалить запись навсегда?')) return;
            transactions = transactions.filter(t => t.id != id);
            save(STORAGE.transactions, transactions);
            if (editId == id) resetForm();
            updateAll();
        }

        function startEdit(id) {
            const t = transactions.find(t => t.id == id);
            if (!t) return;
            editId = t.id;
            editIdInput.value = t.id;
            setCurrentType(t.type);
            categorySelect.value = t.category;
            amountInput.value = t.amount;
            descInput.value = t.description || '';
            dateInput.value = t.date;
            submitBtn.textContent = 'Сохранить';
            cancelEditBtn.classList.remove('hidden');
        }

        function resetForm() {
            form.reset();
            editIdInput.value = '';
            editId = null;
            submitBtn.textContent = 'Добавить';
            cancelEditBtn.classList.add('hidden');
            dateInput.value = new Date().toISOString().split('T')[0];
            setCurrentType('income');
            populateCategorySelect();
        }

        function setCurrentType(type) {
            currentType = type;
            typeBtns.forEach(b => {
                b.classList.remove('active');
                if (b.dataset.type === type) b.classList.add('active');
            });
            populateCategorySelect();
        }

        form.addEventListener('submit', e => {
            e.preventDefault();
            const amount = parseFloat(amountInput.value);
            if (isNaN(amount) || amount <= 0) { alert('Введите сумму'); return; }
            const category = categorySelect.value;
            if (!category) { alert('Выберите категорию'); return; }
            const desc = descInput.value.trim();
            const date = dateInput.value;
            if (editId) {
                const idx = transactions.findIndex(t => t.id == editId);
                if (idx!==-1) transactions[idx] = {...transactions[idx], type:currentType, category, amount, description:desc, date};
            } else {
                transactions.push({ id: Date.now(), type:currentType, category, amount, description:desc, date, archived:false });
            }
            save(STORAGE.transactions, transactions);
            resetForm();
            updateAll();
        });

        cancelEditBtn.onclick = resetForm;
        typeBtns.forEach(b => b.onclick = () => setCurrentType(b.dataset.type));
        filterType.onchange = renderTransactions;
        searchInput.oninput = renderTransactions;

        // Быстрые действия
        function renderQuickChips() {
            const incChips = document.getElementById('quickIncomeChips');
            const expChips = document.getElementById('quickExpenseChips');
            incChips.innerHTML = incomeCategories.slice(0,5).map(c => 
                `<span class="chip income-chip" data-type="income" data-cat="${c}">💰 ${c}</span>`
            ).join('');
            expChips.innerHTML = expenseCategories.slice(0,5).map(c => 
                `<span class="chip expense-chip" data-type="expense" data-cat="${c}">💸 ${c}</span>`
            ).join('');
            document.querySelectorAll('.chip').forEach(chip => {
                chip.onclick = () => {
                    quickTarget = { type: chip.dataset.type, category: chip.dataset.cat };
                    document.getElementById('quickModalTitle').textContent = `Добавить: ${chip.dataset.cat}`;
                    document.getElementById('quickAmount').value = '';
                    document.getElementById('quickDesc').value = '';
                    document.getElementById('quickModal').classList.add('active');
                };
            });
        }

        // Модальное окно
        const quickModal = document.getElementById('quickModal');
        document.getElementById('quickCancel').onclick = () => quickModal.classList.remove('active');
        document.getElementById('quickSubmit').onclick = () => {
            const amount = parseFloat(document.getElementById('quickAmount').value);
            if (!amount || amount<=0) return alert('Введите сумму');
            const desc = document.getElementById('quickDesc').value.trim();
            transactions.push({
                id: Date.now(),
                type: quickTarget.type,
                category: quickTarget.category,
                amount,
                description: desc,
                date: new Date().toISOString().split('T')[0],
                archived: false
            });
            save(STORAGE.transactions, transactions);
            quickModal.classList.remove('active');
            updateAll();
            switchTab('main');
        };
        window.onclick = e => { if (e.target === quickModal) quickModal.classList.remove('active'); };

        // Переключение табов
        function switchTab(tabId) {
            Object.keys(panels).forEach(k => panels[k].classList.remove('active'));
            panels[tabId].classList.add('active');
            tabBtns.forEach(b => b.classList.remove('active'));
            document.querySelector(`.tab-btn[data-tab="${tabId}"]`).classList.add('active');
            if (tabId === 'stats') renderStatistics();
            if (tabId === 'categories') renderCategoryManager();
        }
        tabBtns.forEach(b => b.onclick = () => switchTab(b.dataset.tab));

        // Категории менеджер
        function renderCategoryManager() {
            const incomeList = document.getElementById('incomeCatList');
            const expenseList = document.getElementById('expenseCatList');
            incomeList.innerHTML = incomeCategories.map(c => `
                <li style="display:flex; justify-content:space-between; align-items:center; padding:4px 0;">
                    <span>${c}</span>
                    <div>
                        <button class="small edit-cat-btn" data-type="income" data-old="${c}">✏️</button>
                        <button class="small danger del-cat-btn" data-type="income" data-cat="${c}">🗑️</button>
                    </div>
                </li>`).join('');
            expenseList.innerHTML = expenseCategories.map(c => `
                <li style="display:flex; justify-content:space-between; align-items:center; padding:4px 0;">
                    <span>${c}</span>
                    <div>
                        <button class="small edit-cat-btn" data-type="expense" data-old="${c}">✏️</button>
                        <button class="small danger del-cat-btn" data-type="expense" data-cat="${c}">🗑️</button>
                    </div>
                </li>`).join('');

            document.querySelectorAll('.edit-cat-btn').forEach(b => b.onclick = () => {
                const type = b.dataset.type;
                const oldName = b.dataset.old;
                const newName = prompt('Новое название:', oldName);
                if (!newName || newName.trim()===oldName) return;
                const arr = type==='income' ? incomeCategories : expenseCategories;
                if (arr.includes(newName.trim())) { alert('Такая категория уже есть'); return; }
                const idx = arr.indexOf(oldName);
                if (idx!==-1) arr[idx] = newName.trim();
                transactions.forEach(t => { if (t.type===type && t.category===oldName) t.category = newName.trim(); });
                save(type==='income'?STORAGE.incomeCats:STORAGE.expenseCats, arr);
                save(STORAGE.transactions, transactions);
                updateAll();
            });

            document.querySelectorAll('.del-cat-btn').forEach(b => b.onclick = () => {
                const type = b.dataset.type;
                const cat = b.dataset.cat;
                const arr = type==='income' ? incomeCategories : expenseCategories;
                if (arr.length <= 1) { alert('Нельзя удалить последнюю категорию'); return; }
                const count = transactions.filter(t => t.type===type && t.category===cat).length;
                if (!confirm(`Удалить категорию "${cat}"? Затронуто транзакций: ${count}. Они будут перенесены в "Другое".`)) return;
                arr.splice(arr.indexOf(cat),1);
                const fallback = arr.includes('Другое') ? 'Другое' : arr[0];
                transactions.forEach(t => { if (t.type===type && t.category===cat) t.category = fallback; });
                save(type==='income'?STORAGE.incomeCats:STORAGE.expenseCats, arr);
                save(STORAGE.transactions, transactions);
                updateAll();
            });
        }
        document.getElementById('addIncomeCatBtn').onclick = () => addCategory('income');
        document.getElementById('addExpenseCatBtn').onclick = () => addCategory('expense');
        addCategoryBtn.onclick = () => addCategory(currentType);

        function addCategory(type) {
            const name = prompt('Название категории:');
            if (!name || !name.trim()) return;
            const arr = type==='income' ? incomeCategories : expenseCategories;
            if (arr.includes(name.trim())) { alert('Уже существует'); return; }
            arr.push(name.trim());
            save(type==='income'?STORAGE.incomeCats:STORAGE.expenseCats, arr);
            if (type===currentType) populateCategorySelect();
            updateAll();
        }

        // Статистика и советы
        let expenseChartInstance, trendChartInstance;
        function renderStatistics() {
            const periodDays = parseInt(document.getElementById('statsPeriod').value);
            const cutoff = new Date();
            cutoff.setDate(cutoff.getDate() - periodDays);
            const filtered = transactions.filter(t => new Date(t.date) >= cutoff && !t.archived);

            // Расходы по категориям (круговая)
            const expensesByCat = {};
            filtered.filter(t=>t.type==='expense').forEach(t => {
                expensesByCat[t.category] = (expensesByCat[t.category]||0) + t.amount;
            });
            const ctx1 = document.getElementById('expenseChart').getContext('2d');
            if (expenseChartInstance) expenseChartInstance.destroy();
            if (Object.keys(expensesByCat).length) {
                expenseChartInstance = new Chart(ctx1, {
                    type: 'doughnut',
                    data: {
                        labels: Object.keys(expensesByCat),
                        datasets: [{
                            data: Object.values(expensesByCat),
                            backgroundColor: ['#e74c3c','#e67e22','#f1c40f','#2ecc71','#3498db','#9b59b6','#1abc9c','#e84393']
                        }]
                    },
                    options: { responsive: true, plugins: { legend: { position: 'bottom' } } }
                });
            } else {
                ctx1.canvas.style.display = 'none';
            }

            // Динамика по дням/месяцам
            const trendMap = {};
            filtered.forEach(t => {
                const d = new Date(t.date);
                const key = periodDays<=30 ? d.toISOString().split('T')[0] : `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}`;
                if (!trendMap[key]) trendMap[key] = {income:0, expense:0};
                trendMap[key][t.type] += t.amount;
            });
            const sortedKeys = Object.keys(trendMap).sort();
            const ctx2 = document.getElementById('trendChart').getContext('2d');
            if (trendChartInstance) trendChartInstance.destroy();
            if (sortedKeys.length) {
                trendChartInstance = new Chart(ctx2, {
                    type: 'line',
                    data: {
                        labels: sortedKeys,
                        datasets: [
                            { label: 'Доходы', data: sortedKeys.map(k=>trendMap[k].income), borderColor: '#2ecc71', tension: 0.3, fill: false },
                            { label: 'Расходы', data: sortedKeys.map(k=>trendMap[k].expense), borderColor: '#e74c3c', tension: 0.3, fill: false }
                        ]
                    },
                    options: { responsive: true }
                });
            }

            // Советы
            const totalInc = filtered.filter(t=>t.type==='income').reduce((s,t)=>s+t.amount,0);
            const totalExp = filtered.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0);
            let advice = '';
            if (totalExp > totalInc) advice += '⚠️ Ваши расходы превышают доходы за выбранный период. Попробуйте сократить необязательные траты.<br>';
            const topCat = Object.entries(expensesByCat).sort((a,b)=>b[1]-a[1])[0];
            if (topCat && totalExp>0 && (topCat[1]/totalExp) > 0.4) advice += `💡 Категория «${topCat[0]}» занимает более 40% расходов. Возможно, стоит её оптимизировать.<br>`;
            const cafeCount = filtered.filter(t=>t.category==='Кафе' && t.type==='expense').length;
            if (cafeCount > 5) advice += '🍽️ Вы часто тратите в «Кафе». Попробуйте готовить дома — это сэкономит бюджет.<br>';
            if (!advice) advice = '✅ Финансовое здоровье в порядке. Так держать!';
            document.getElementById('adviceContainer').innerHTML = `<div class="advice-box">${advice}</div>`;
        }

        document.getElementById('statsPeriod').onchange = renderStatistics;

        function updateAll() {
            updateBalance();
            renderTransactions();
            renderArchive();
            renderQuickChips();
            if (panels.stats.classList.contains('active')) renderStatistics();
            if (panels.categories.classList.contains('active')) renderCategoryManager();
            populateCategorySelect();
        }

        // Инициализация
        populateCategorySelect();
        updateAll();
        resetForm();
        setCurrentType('income');
        // При клике на архив и категории обновляем их содержимое
        window.updateAll = updateAll;
    })();
</script>
</body>
</html>
