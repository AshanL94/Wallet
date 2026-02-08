[setup.js](https://github.com/user-attachments/files/25161866/setup.js)
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Personal POS - Salary & Expense Tracker</title>

    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Dexie JS -->
    <script src="https://unpkg.com/dexie/dist/dexie.js"></script>

    <!-- FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Chart.js (Optional but good for analytics) -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Outfit', 'sans-serif'],
                    },
                    colors: {
                        dark: {
                            900: '#1a1b26',
                            800: '#24283b',
                            700: '#414868',
                            600: '#565f89',
                        },
                        accent: {
                            purple: '#bb9af7',
                            blue: '#7aa2f7',
                            cyan: '#7dcfff',
                            green: '#9ece6a',
                            orange: '#ff9e64',
                            red: '#f7768e',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #1a1b26;
            color: #c0caf5;
        }

        .glass-panel {
            background: rgba(36, 40, 59, 0.7);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(122, 162, 247, 0.1);
        }

        .category-card {
            transition: all 0.2s ease;
        }

        .category-card:active {
            transform: scale(0.95);
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: #1a1b26;
        }

        ::-webkit-scrollbar-thumb {
            background: #414868;
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: #565f89;
        }

        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }

        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>

<body class="h-screen overflow-hidden flex flex-col md:flex-row">

    <!-- Login Section -->
    <div id="login-overlay" class="fixed inset-0 z-[100] bg-dark-900 flex items-center justify-center p-4">
        <div class="glass-panel w-full max-w-md p-8 rounded-3xl shadow-2xl border border-dark-700">
            <div class="text-center mb-8">
                <div
                    class="w-20 h-20 bg-accent-blue/20 rounded-2xl flex items-center justify-center text-accent-blue text-4xl mx-auto mb-4">
                    <i class="fas fa-lock text-accent-blue"></i>
                </div>
                <h1 class="text-3xl font-bold text-white mb-2">Welcome Back</h1>
                <p class="text-dark-600">Please enter your credentials to continue</p>
            </div>
            <form onsubmit="handleLogin(event)" class="space-y-6">
                <div>
                    <label
                        class="block text-xs font-medium text-dark-600 mb-2 uppercase tracking-wider">Username</label>
                    <div class="relative">
                        <span class="absolute left-4 top-1/2 -translate-y-1/2 text-dark-600"><i
                                class="fas fa-user"></i></span>
                        <input type="text" id="login-username" required
                            class="w-full bg-dark-800 border border-dark-700 rounded-xl py-4 pl-12 pr-4 text-white focus:outline-none focus:border-accent-blue transition-all"
                            placeholder="Username">
                    </div>
                </div>
                <div>
                    <label
                        class="block text-xs font-medium text-dark-600 mb-2 uppercase tracking-wider">Password</label>
                    <div class="relative">
                        <span class="absolute left-4 top-1/2 -translate-y-1/2 text-dark-600"><i
                                class="fas fa-key"></i></span>
                        <input type="password" id="login-password" required
                            class="w-full bg-dark-800 border border-dark-700 rounded-xl py-4 pl-12 pr-4 text-white focus:outline-none focus:border-accent-blue transition-all"
                            placeholder="••••••••">
                    </div>
                </div>
                <button type="submit"
                    class="w-full py-4 bg-accent-blue hover:bg-blue-500 text-dark-900 font-bold rounded-xl transition-all shadow-lg shadow-accent-blue/20 flex items-center justify-center gap-2">
                    <span>Unlock System</span>
                    <i class="fas fa-door-open"></i>
                </button>
            </form>
        </div>
    </div>

    <!-- Sidebar / Summary Section -->
    <aside
        class="w-full md:w-1/3 lg:w-1/4 bg-dark-800 flex flex-col border-r border-dark-700 h-1/4 md:h-full z-10 shadow-xl">
        <div class="p-6 flex-1 flex flex-col justify-between">
            <div>
                <h1 class="text-2xl font-bold text-accent-blue mb-1"><i class="fas fa-wallet mr-2"></i>Wallet</h1>
                <p class="text-xs text-dark-600 uppercase tracking-widest mb-6">Personal Finance</p>

                <!-- Balance Card -->
                <div class="glass-panel rounded-2xl p-6 mb-6 relative overflow-hidden group">
                    <div
                        class="absolute -right-4 -top-4 w-24 h-24 bg-accent-blue opacity-10 rounded-full blur-xl group-hover:scale-150 transition-transform duration-500">
                    </div>
                    <p class="text-dark-600 text-sm font-medium mb-1">Remaining Balance</p>
                    <h2 class="text-4xl font-bold text-white mb-2" id="current-balance">LKR 0.00</h2>
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-accent-green flex items-center gap-1">
                            <i class="fas fa-arrow-up"></i> Salary: <span id="salary-display">0</span>
                        </span>
                        <button onclick="openSalaryModal()"
                            class="text-accent-blue hover:text-white transition-colors cursor-pointer">
                            <i class="fas fa-edit"></i> Edit
                        </button>
                    </div>
                </div>

                <!-- Daily Summary -->
                <div class="mb-6">
                    <h3 class="text-sm font-semibold text-white mb-3 flex justify-between items-center">
                        Today's Spending <span class="bg-dark-700 text-xs px-2 py-0.5 rounded text-accent-orange"
                            id="today-total">LKR 0</span>
                    </h3>
                    <div class="space-y-3 h-32 overflow-y-auto pr-1" id="recent-transactions-list">
                        <!-- Items injected by JS -->
                        <div class="text-center text-dark-600 text-sm py-4">No transactions today</div>
                    </div>
                </div>
            </div>

            <!-- Quick Stats / Buttons -->
            <div class="grid grid-cols-2 gap-2 mb-3">
                <button onclick="openHistoryModal()"
                    class="py-3 bg-dark-700 hover:bg-dark-600 rounded-xl text-white font-medium transition-all flex flex-col items-center justify-center gap-1">
                    <i class="fas fa-history text-lg"></i>
                    <span class="text-xs">History</span>
                </button>
                <button onclick="openAnalyticsModal()"
                    class="py-3 bg-dark-700 hover:bg-dark-600 rounded-xl text-white font-medium transition-all flex flex-col items-center justify-center gap-1">
                    <i class="fas fa-chart-pie text-lg text-accent-purple"></i>
                    <span class="text-xs">Analytics</span>
                </button>
            </div>

            <button onclick="openIncomeModal()"
                class="w-full py-3 bg-accent-green hover:bg-green-500 rounded-xl text-dark-900 font-bold transition-all mb-3 flex items-center justify-center gap-2">
                <i class="fas fa-plus-circle"></i> Add Income
            </button>

            <div class="grid grid-cols-2 gap-2 mb-3">
                <button onclick="openPasswordModal()"
                    class="py-2 bg-dark-700/50 hover:bg-dark-600 rounded-xl text-dark-400 hover:text-white transition-all flex items-center justify-center gap-2">
                    <i class="fas fa-key text-xs"></i>
                    <span class="text-[10px] uppercase font-bold tracking-tighter">Security</span>
                </button>
                <button onclick="resetData()"
                    class="py-2 bg-dark-700/50 hover:bg-accent-red/20 rounded-xl text-dark-400 hover:text-accent-red transition-all flex items-center justify-center gap-2">
                    <i class="fas fa-sync text-xs"></i>
                    <span class="text-[10px] uppercase font-bold tracking-tighter">Reset</span>
                </button>
            </div>
        </div>
    </aside>

    <!-- Main Content / Categories Grid -->
    <main class="flex-1 bg-dark-900 h-3/4 md:h-full relative overflow-hidden flex flex-col">
        <!-- Header with Tabs -->
        <header class="p-6 pb-2">
            <div class="flex items-center justify-between mb-4">
                <h2 class="text-xl font-semibold text-white">Categories</h2>
            </div>

            <!-- Tabs -->
            <div class="flex space-x-2 overflow-x-auto pb-2 no-scrollbar">
                <button onclick="switchTab('all')" id="tab-all"
                    class="px-4 py-2 rounded-xl text-sm font-bold bg-dark-700 text-white transition-all border border-transparent">
                    All
                </button>
                <button onclick="switchTab('essential')" id="tab-essential"
                    class="px-4 py-2 rounded-xl text-sm font-bold bg-dark-800 text-dark-400 hover:text-accent-green hover:bg-dark-800/80 border border-transparent transition-all">
                    Essentials
                </button>
                <button onclick="switchTab('transport')" id="tab-transport"
                    class="px-4 py-2 rounded-xl text-sm font-bold bg-dark-800 text-dark-400 hover:text-accent-blue hover:bg-dark-800/80 border border-transparent transition-all">
                    Transport
                </button>
                <button onclick="switchTab('lifestyle')" id="tab-lifestyle"
                    class="px-4 py-2 rounded-xl text-sm font-bold bg-dark-800 text-dark-400 hover:text-accent-purple hover:bg-dark-800/80 border border-transparent transition-all">
                    Lifestyle
                </button>
            </div>
        </header>

        <!-- Categories Grid -->
        <div class="p-6 pt-4 grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4 overflow-y-auto pb-24"
            id="categories-grid">
            <!-- Categories injected by JS -->
        </div>
    </main>

    <!-- Analytics Modal -->
    <div id="analytics-modal"
        class="fixed inset-0 z-50 bg-black/90 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="bg-dark-800 w-full max-w-lg rounded-2xl shadow-xl border border-dark-700 p-6 relative">
            <button onclick="document.getElementById('analytics-modal').classList.add('hidden')"
                class="absolute top-4 right-4 text-dark-600 hover:text-white">
                <i class="fas fa-times text-xl"></i>
            </button>
            <h3 class="text-xl font-bold text-white mb-6">Expense Breakdown</h3>
            <div class="w-full h-64">
                <canvas id="expenseChart"></canvas>
            </div>
            <div id="analytics-legend" class="mt-4 space-y-2 max-h-40 overflow-y-auto">
                <!-- Legend items injected by JS -->
            </div>
        </div>
    </div>

    <!-- Income Modal -->
    <div id="income-modal"
        class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div
            class="bg-dark-800 w-full max-w-md rounded-2xl shadow-2xl border border-dark-700 transform transition-all p-6">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-xl font-bold text-white flex items-center gap-2">
                    <div
                        class="w-8 h-8 rounded-lg bg-accent-green/10 flex items-center justify-center text-accent-green text-sm">
                        <i class="fas fa-wallet"></i>
                    </div>
                    <span>Add / Edit Income</span>
                </h3>
                <button onclick="document.getElementById('income-modal').classList.add('hidden')"
                    class="text-dark-600 hover:text-white transition-colors">
                    <i class="fas fa-times text-xl"></i>
                </button>
            </div>
            <form id="income-form" onsubmit="handleIncomeSubmit(event)">
                <input type="hidden" id="income-id">
                <div class="space-y-4">
                    <div>
                        <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Date</label>
                        <input type="date" id="income-date" required
                            class="w-full bg-dark-900 border border-dark-700 rounded-xl py-3 px-4 text-white focus:outline-none focus:border-accent-green transition-all mb-4">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Amount (LKR)</label>
                        <div class="relative">
                            <span class="absolute left-4 top-1/2 -translate-y-1/2 text-dark-600 font-bold">LKR</span>
                            <input type="number" id="income-amount" required min="1" step="0.01"
                                class="w-full bg-dark-900 border border-dark-700 rounded-xl py-4 pl-14 pr-4 text-2xl font-bold text-white focus:outline-none focus:border-accent-green focus:ring-1 focus:ring-accent-green transition-all"
                                placeholder="0.00">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Source / Note</label>
                        <input type="text" id="income-note" required
                            class="w-full bg-dark-900 border border-dark-700 rounded-xl py-3 px-4 text-white focus:outline-none focus:border-accent-green transition-all"
                            placeholder="e.g. Bonus, Sold Bike">
                    </div>
                </div>
                <button type="submit"
                    class="w-full mt-6 bg-accent-green hover:bg-green-500 text-dark-900 font-bold py-4 rounded-xl transition-all flex justify-center items-center gap-2">
                    <span>Save Income</span>
                    <i class="fas fa-check"></i>
                </button>
            </form>
        </div>
    </div>

    <!-- Transaction Modal -->
    <div id="transaction-modal"
        class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="bg-dark-800 w-full max-w-md rounded-2xl shadow-2xl border border-dark-700 transform transition-all scale-95 opacity-0"
            id="modal-content">
            <div class="p-6">
                <div class="flex justify-between items-center mb-6">
                    <h3 class="text-xl font-bold text-white flex items-center gap-2">
                        <div id="modal-category-icon"
                            class="w-8 h-8 rounded-lg bg-accent-blue/10 flex items-center justify-center text-accent-blue text-sm">
                            <i class="fas fa-tag"></i>
                        </div>
                        <span id="modal-category-name">Category</span>
                    </h3>
                    <button onclick="closeModal()" class="text-dark-600 hover:text-white transition-colors">
                        <i class="fas fa-times text-xl"></i>
                    </button>
                </div>

                <form id="transaction-form" onsubmit="handleTransactionSubmit(event)">
                    <div class="space-y-4">
                        <div>
                            <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Date</label>
                            <input type="date" id="transaction-date" required
                                class="w-full bg-dark-900 border border-dark-700 rounded-xl py-3 px-4 text-white focus:outline-none focus:border-accent-blue transition-all">
                        </div>
                        <div>
                            <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Amount (LKR)</label>
                            <div class="relative">
                                <span
                                    class="absolute left-4 top-1/2 -translate-y-1/2 text-dark-600 font-bold">LKR</span>
                                <input type="number" id="amount-input" required min="1" step="0.01"
                                    class="w-full bg-dark-900 border border-dark-700 rounded-xl py-4 pl-14 pr-4 text-2xl font-bold text-white focus:outline-none focus:border-accent-blue focus:ring-1 focus:ring-accent-blue transition-all"
                                    placeholder="0.00" autofocus>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Note
                                (Optional)</label>
                            <input type="text" id="note-input"
                                class="w-full bg-dark-900 border border-dark-700 rounded-xl py-3 px-4 text-white focus:outline-none focus:border-accent-blue transition-all"
                                placeholder="e.g. Dinner with friends">
                        </div>

                        <!-- Quick Amounts -->
                        <div class="flex gap-2 overflow-x-auto pb-2" id="quick-amounts">
                            <button type="button" onclick="setAmount(100)"
                                class="px-3 py-1 bg-dark-700 rounded-lg text-xs text-white hover:bg-accent-blue hover:text-dark-900 transition-colors">100</button>
                            <button type="button" onclick="setAmount(500)"
                                class="px-3 py-1 bg-dark-700 rounded-lg text-xs text-white hover:bg-accent-blue hover:text-dark-900 transition-colors">500</button>
                            <button type="button" onclick="setAmount(1000)"
                                class="px-3 py-1 bg-dark-700 rounded-lg text-xs text-white hover:bg-accent-blue hover:text-dark-900 transition-colors">1000</button>
                            <button type="button" onclick="setAmount(5000)"
                                class="px-3 py-1 bg-dark-700 rounded-lg text-xs text-white hover:bg-accent-blue hover:text-dark-900 transition-colors">5000</button>
                        </div>
                    </div>

                    <button type="submit"
                        class="w-full mt-6 bg-accent-blue hover:bg-blue-400 text-dark-900 font-bold py-4 rounded-xl transition-all transform active:scale-95 flex justify-center items-center gap-2">
                        <span>Save Transaction</span>
                        <i class="fas fa-check"></i>
                    </button>
                </form>
            </div>
        </div>
    </div>

    <!-- Salary Modal -->
    <div id="salary-modal"
        class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="bg-dark-800 w-full max-w-sm rounded-2xl shadow-xl border border-dark-700 p-6">
            <h3 class="text-xl font-bold text-white mb-4">Set Monthly Salary</h3>
            <form onsubmit="saveSalary(event)">
                <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Monthly Income (LKR)</label>
                <input type="number" id="salary-input" required min="0" step="0.01"
                    class="w-full bg-dark-900 border border-dark-700 rounded-xl py-3 px-4 text-xl font-bold text-white focus:outline-none focus:border-accent-green mb-4"
                    placeholder="0.00">

                <div class="flex gap-3">
                    <button type="button" onclick="document.getElementById('salary-modal').classList.add('hidden')"
                        class="flex-1 py-3 bg-dark-700 rounded-xl text-white hover:bg-dark-600">Cancel</button>
                    <button type="submit"
                        class="flex-1 py-3 bg-accent-green text-dark-900 font-bold rounded-xl hover:bg-green-400">Save</button>
                </div>
            </form>
        </div>
    </div>

    <!-- History Modal -->
    <div id="history-modal" class="fixed inset-0 z-50 bg-black/90 backdrop-blur-sm hidden flex flex-col p-4 md:p-10">
        <div
            class="bg-dark-800 w-full h-full max-w-4xl mx-auto rounded-2xl shadow-2xl border border-dark-700 flex flex-col overflow-hidden">
            <div class="p-6 border-b border-dark-700 flex justify-between items-center bg-dark-800">
                <h3 class="text-xl font-bold text-white">Transaction History</h3>
                <button onclick="document.getElementById('history-modal').classList.add('hidden')"
                    class="text-dark-600 hover:text-white">
                    <i class="fas fa-times text-xl"></i>
                </button>
            </div>

            <div class="p-4 bg-dark-900 border-b border-dark-700">
                <input type="text" id="search-history" oninput="renderHistory()" placeholder="Search transactions..."
                    class="w-full bg-dark-800 border border-dark-700 rounded-xl py-2 px-4 text-white focus:outline-none focus:border-accent-blue">
            </div>

            <div class="flex-1 overflow-y-auto p-0">
                <table class="w-full text-left border-collapse">
                    <thead class="bg-dark-700 text-dark-300 sticky top-0">
                        <tr>
                            <th class="p-4 text-xs font-bold uppercase text-dark-400">Date</th>
                            <th class="p-4 text-xs font-bold uppercase text-dark-400">Category</th>
                            <th class="p-4 text-xs font-bold uppercase text-dark-400">Note</th>
                            <th class="p-4 text-xs font-bold uppercase text-dark-400 text-right">Amount</th>
                            <th class="p-4 text-xs font-bold uppercase text-dark-400 text-center">Action</th>
                        </tr>
                    </thead>
                    <tbody id="history-table-body" class="divide-y divide-dark-700 text-sm text-gray-300">
                        <!-- History Rows -->
                    </tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- Change Password Modal -->
    <div id="password-modal"
        class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="bg-dark-800 w-full max-w-sm rounded-2xl shadow-xl border border-dark-700 p-6 relative">
            <button onclick="document.getElementById('password-modal').classList.add('hidden')"
                class="absolute top-4 right-4 text-dark-600 hover:text-white">
                <i class="fas fa-times text-xl"></i>
            </button>
            <h3 class="text-xl font-bold text-white mb-6 flex items-center gap-2">
                <i class="fas fa-shield-alt text-accent-blue"></i> Update Security
            </h3>
            <form onsubmit="handlePasswordChange(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">Current Password</label>
                    <input type="password" id="current-pw" required
                        class="w-full bg-dark-900 border border-dark-700 rounded-xl py-3 px-4 text-white focus:outline-none focus:border-accent-blue"
                        placeholder="Current Password">
                </div>
                <div>
                    <label class="block text-xs font-medium text-dark-600 mb-1 uppercase">New Password</label>
                    <input type="password" id="new-pw" required
                        class="w-full bg-dark-900 border border-dark-700 rounded-xl py-3 px-4 text-white focus:outline-none focus:border-accent-blue"
                        placeholder="New Password">
                </div>
                <button type="submit"
                    class="w-full py-4 bg-accent-blue text-dark-900 font-bold rounded-xl hover:bg-blue-400 transition-all shadow-lg shadow-accent-blue/10 mt-2">
                    Update Password
                </button>
            </form>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 transform translate-y-20 transition-all duration-300 opacity-0">
        <div class="bg-accent-green text-dark-900 px-6 py-3 rounded-xl shadow-lg font-bold flex items-center gap-2">
            <i class="fas fa-check-circle"></i>
            <span id="toast-message">Success!</span>
        </div>
    </div>

    <script>
        const db = new Dexie("POS_Expense_Tracker");
        db.version(2).stores({
            transactions: '++id, category, amount, note, timestamp',
            settings: 'id, key, value' // id=1: salary, id=2: password, id=3: username
        }).upgrade(tx => {
            // No changes needed for existing tables, dexie handles addition
        });

        // --- Auth State ---
        let currentPassword = '1234';
        let currentUsername = 'Oshan';
        let isLoggedIn = false;

        // --- State ---
        let currentSalary = 0;
        let currentBalance = 0;
        let selectedCategory = null;
        let currentTab = 'all';
        let editingTransactionId = null; // For editing transaction

        // --- Categories Configuration ---
        const categories = [
            // Essentials
            { id: 'foods', name: 'Foods', icon: 'fa-utensils', color: 'bg-accent-green', type: 'essential' },
            { id: 'home', name: 'Home', icon: 'fa-home', color: 'bg-accent-green', type: 'essential' },
            { id: 'internet', name: 'Internet (Dialog)', icon: 'fa-wifi', color: 'bg-accent-green', type: 'essential' },
            { id: 'finance', name: 'Finance', icon: 'fa-chart-line', color: 'bg-accent-green', type: 'essential' },
            { id: 'loan', name: 'Loan', icon: 'fa-hand-holding-usd', color: 'bg-accent-green', type: 'essential' },

            // Transport
            { id: 'fuel', name: 'Fuel', icon: 'fa-gas-pump', color: 'bg-accent-blue', type: 'transport' },
            { id: 'repair', name: 'Bike Repair', icon: 'fa-tools', color: 'bg-accent-blue', type: 'transport' },
            { id: 'travel', name: 'Travelling', icon: 'fa-bus', color: 'bg-accent-blue', type: 'transport' },

            // Lifestyle
            { id: 'alcohol', name: 'Alcohol', icon: 'fa-wine-bottle', color: 'bg-accent-purple', type: 'lifestyle' },
            { id: 'cigarettes', name: 'Cigarettes', icon: 'fa-smoking', color: 'bg-accent-purple', type: 'lifestyle' },
            { id: 'cricket', name: 'Indoor Cricket', icon: 'fa-baseball-ball', color: 'bg-accent-purple', type: 'lifestyle' },
            { id: 'online', name: 'Online Purchase', icon: 'fa-shopping-cart', color: 'bg-accent-purple', type: 'lifestyle' },
            { id: 'streaming', name: 'Movie/TV', icon: 'fa-tv', color: 'bg-accent-purple', type: 'lifestyle' },
        ];

        let expenseChart = null;

        // --- Initialization ---
        document.addEventListener('DOMContentLoaded', async () => {
            await loadSettings();
            checkAuth();
            renderCategories();
            updateDashboard();
        });

        // --- Auth Core ---
        function checkAuth() {
            const session = sessionStorage.getItem('pos_session');
            if (session === 'active') {
                document.getElementById('login-overlay').classList.add('hidden');
                isLoggedIn = true;
            }
        }

        async function handleLogin(e) {
            e.preventDefault();
            const user = document.getElementById('login-username').value;
            const pass = document.getElementById('login-password').value;

            if (user === currentUsername && pass === currentPassword) {
                document.getElementById('login-overlay').classList.add('hidden');
                sessionStorage.setItem('pos_session', 'active');
                isLoggedIn = true;
                showToast('Welcome back, ' + user + '!');
            } else {
                showToast('Invalid credentials', 'error');
            }
        }

        function openPasswordModal() {
            document.getElementById('password-modal').classList.remove('hidden');
        }

        async function handlePasswordChange(e) {
            e.preventDefault();
            const current = document.getElementById('current-pw').value;
            const newPw = document.getElementById('new-pw').value;

            if (current !== currentPassword) {
                showToast('Current password incorrect', 'error');
                return;
            }

            if (newPw.length < 1) {
                showToast('Please enter a valid password', 'error');
                return;
            }

            currentPassword = newPw;
            await db.settings.put({ id: 2, key: 'password', value: newPw });

            document.getElementById('current-pw').value = '';
            document.getElementById('new-pw').value = '';
            document.getElementById('password-modal').classList.add('hidden');
            showToast('Password updated successfully');
        }

        // --- Core Functions ---

        async function loadSettings() {
            // Salary
            const salarySetting = await db.settings.get(1);
            if (salarySetting) {
                currentSalary = parseFloat(salarySetting.value);
            } else {
                await db.settings.put({ id: 1, key: 'salary', value: 0 });
                currentSalary = 0;
            }

            // Password
            const pwSetting = await db.settings.get(2);
            if (pwSetting) {
                currentPassword = pwSetting.value;
            } else {
                await db.settings.put({ id: 2, key: 'password', value: '1234' });
            }

            // Username
            const userSetting = await db.settings.get(3);
            if (userSetting) {
                currentUsername = userSetting.value;
            } else {
                await db.settings.put({ id: 3, key: 'username', value: 'Oshan' });
            }

            updateSalaryDisplay();
        }

        function updateSalaryDisplay() {
            document.getElementById('salary-display').textContent = formatCurrency(currentSalary);
            document.getElementById('salary-input').value = currentSalary;
        }

        async function updateDashboard() {
            const allTransactions = await db.transactions.toArray();
            const expenses = allTransactions.filter(tx => tx.type !== 'income');
            const incomes = allTransactions.filter(tx => tx.type === 'income');

            const totalExpenses = expenses.reduce((sum, tx) => sum + tx.amount, 0);
            const totalIncome = incomes.reduce((sum, tx) => sum + tx.amount, 0);

            currentBalance = (currentSalary + totalIncome) - totalExpenses;

            const balanceEl = document.getElementById('current-balance');
            balanceEl.textContent = formatCurrency(currentBalance);

            if (currentBalance < 0) {
                balanceEl.classList.remove('text-white', 'text-accent-green');
                balanceEl.classList.add('text-accent-red');
            } else {
                balanceEl.classList.remove('text-accent-red');
                balanceEl.classList.add('text-white');
            }

            const today = new Date().toDateString();
            const todayAll = allTransactions.filter(tx => new Date(tx.timestamp).toDateString() === today);
            const todayExpensesTotal = todayAll.filter(tx => tx.type !== 'income').reduce((sum, tx) => sum + tx.amount, 0);
            const todayIncomeTotal = todayAll.filter(tx => tx.type === 'income').reduce((sum, tx) => sum + tx.amount, 0);

            const todayNet = todayIncomeTotal - todayExpensesTotal;
            const todayTotalEl = document.getElementById('today-total');
            todayTotalEl.textContent = (todayNet >= 0 ? '+' : '') + formatCurrency(todayNet);
            todayTotalEl.className = todayNet >= 0 ? 'bg-dark-700 text-xs px-2 py-0.5 rounded text-accent-green' : 'bg-dark-700 text-xs px-2 py-0.5 rounded text-accent-red';

            renderRecentList(todayAll.reverse().slice(0, 5));
        }

        function renderCategories() {
            const grid = document.getElementById('categories-grid');
            grid.innerHTML = '';

            const filteredCategories = currentTab === 'all'
                ? categories
                : categories.filter(cat => cat.type === currentTab);

            filteredCategories.forEach(cat => {
                const card = document.createElement('div');
                let colorClass = cat.color.replace('bg-', 'text-');
                let bgClass = cat.color + '/10';
                let hoverBorderClass = cat.color.includes('green') ? 'hover:border-accent-green' :
                    (cat.color.includes('blue') ? 'hover:border-accent-blue' : 'hover:border-accent-purple');

                card.className = `category-card cursor-pointer p-4 rounded-2xl border border-dark-700 bg-dark-800 ${hoverBorderClass} transition-all group relative overflow-hidden`;
                card.onclick = () => openTransactionModal(cat);

                card.innerHTML = `
                    <div class="absolute inset-0 bg-gradient-to-br from-transparent to-black/20 pointer-events-none"></div>
                    <div class="relative z-10 flex flex-col items-center justify-center gap-3 py-2">
                        <div class="w-14 h-14 rounded-full ${bgClass} flex items-center justify-center text-2xl ${colorClass} group-hover:scale-110 transition-transform shadow-lg shadow-${cat.color.replace('bg-', '')}/10">
                            <i class="fas ${cat.icon}"></i>
                        </div>
                        <h3 class="font-semibold text-gray-200 text-sm text-center">${cat.name}</h3>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function switchTab(tab) {
            currentTab = tab;
            renderCategories();
            updateTabStyles();
        }

        function updateTabStyles() {
            const tabs = ['all', 'essential', 'transport', 'lifestyle'];
            const activeClassMap = {
                'all': 'bg-dark-700 text-white',
                'essential': 'bg-accent-green text-dark-900 border-accent-green',
                'transport': 'bg-accent-blue text-dark-900 border-accent-blue',
                'lifestyle': 'bg-accent-purple text-dark-900 border-accent-purple'
            };

            tabs.forEach(t => {
                const btn = document.getElementById(`tab-${t}`);
                btn.className = `px-4 py-2 rounded-xl text-sm font-bold border border-transparent transition-all`;

                if (t === currentTab) {
                    btn.className += ` ${activeClassMap[t]}`;
                } else {
                    btn.className += ` bg-dark-800 text-dark-400 hover:text-white hover:bg-dark-700`;
                    if (t === 'essential') btn.classList.add('hover:text-accent-green');
                    if (t === 'transport') btn.classList.add('hover:text-accent-blue');
                    if (t === 'lifestyle') btn.classList.add('hover:text-accent-purple');
                }
            });
        }

        function renderRecentList(transactions) {
            const list = document.getElementById('recent-transactions-list');
            if (transactions.length === 0) {
                list.innerHTML = `<div class="text-center text-dark-600 text-xs py-4 italic">No expenses yet today</div>`;
                return;
            }

            list.innerHTML = transactions.map(tx => {
                const isIncome = tx.type === 'income';
                const cat = isIncome ? { name: 'Income', icon: 'fa-plus-circle', color: 'bg-accent-green' } : (categories.find(c => c.id === tx.category) || { name: tx.category, icon: 'fa-question', color: 'bg-gray-500' });
                const colorClass = cat.color.replace('bg-', 'text-');
                const amountSign = isIncome ? '+' : '-';
                const amountColor = isIncome ? 'text-accent-green' : 'text-white group-hover:text-accent-red';

                return `
                    <div class="flex items-center justify-between p-2 rounded-lg hover:bg-dark-700/50 transition-colors group cursor-default">
                        <div class="flex items-center gap-3">
                            <div class="w-8 h-8 rounded-full bg-dark-900 flex items-center justify-center text-xs ${colorClass}">
                                <i class="fas ${cat.icon}"></i>
                            </div>
                            <div class="flex flex-col">
                                <span class="text-xs font-semibold text-gray-300">${cat.name}</span>
                                <span class="text-[10px] text-dark-600 truncate max-w-[100px]">${tx.note || new Date(tx.timestamp).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}</span>
                            </div>
                        </div>
                        <span class="text-sm font-bold ${amountColor} transition-colors">${amountSign}${formatCurrency(tx.amount).replace('LKR', '')}</span>
                    </div>
                `;
            }).join('');
        }

        function openTransactionModal(category) {
            selectedCategory = category;
            editingTransactionId = null;

            const modal = document.getElementById('transaction-modal');
            document.getElementById('modal-category-name').textContent = category.name;
            const iconContainer = document.getElementById('modal-category-icon');

            let colorClass = category.color.replace('bg-', 'text-');
            let bgClass = category.color + '/10';
            iconContainer.className = `w-10 h-10 rounded-xl ${bgClass} flex items-center justify-center ${colorClass} text-lg shadow-lg`;
            iconContainer.innerHTML = `<i class="fas ${category.icon}"></i>`;

            document.getElementById('amount-input').value = '';
            document.getElementById('note-input').value = '';
            document.getElementById('transaction-date').value = new Date().toISOString().split('T')[0];

            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.add('backdrop-blur-md');
                document.getElementById('modal-content').classList.remove('scale-95', 'opacity-0');
                document.getElementById('modal-content').classList.add('scale-100', 'opacity-100');
                document.getElementById('amount-input').focus();
            }, 10);
        }

        async function editTransaction(id) {
            const tx = await db.transactions.get(id);
            if (!tx) return;

            if (tx.type === 'income') {
                openIncomeModal(tx);
            } else {
                const cat = categories.find(c => c.id === tx.category) || { name: 'Unknown', icon: 'fa-question', color: 'bg-gray-500' };
                selectedCategory = cat;
                editingTransactionId = id;

                const modal = document.getElementById('transaction-modal');
                document.getElementById('modal-category-name').textContent = 'Edit: ' + cat.name;

                const iconContainer = document.getElementById('modal-category-icon');
                let colorClass = cat.color ? cat.color.replace('bg-', 'text-') : 'text-gray-500';
                let bgClass = cat.color ? cat.color + '/10' : 'bg-gray-500/10';
                iconContainer.className = `w-10 h-10 rounded-xl ${bgClass} flex items-center justify-center ${colorClass} text-lg shadow-lg`;
                iconContainer.innerHTML = `<i class="fas ${cat.icon || 'fa-tag'}"></i>`;

                document.getElementById('amount-input').value = tx.amount;
                document.getElementById('note-input').value = tx.note || '';
                document.getElementById('transaction-date').value = new Date(tx.timestamp).toISOString().split('T')[0];

                modal.classList.remove('hidden');
                document.getElementById('modal-content').classList.remove('scale-95', 'opacity-0');
            }
        }

        function closeModal() {
            editingTransactionId = null;
            const modal = document.getElementById('transaction-modal');
            document.getElementById('modal-content').classList.remove('scale-100', 'opacity-100');
            document.getElementById('modal-content').classList.add('scale-95', 'opacity-0');
            setTimeout(() => {
                modal.classList.add('hidden');
                modal.classList.remove('backdrop-blur-md');
            }, 200);
        }

        function setAmount(val) {
            document.getElementById('amount-input').value = val;
            document.getElementById('note-input').focus();
        }

        async function handleTransactionSubmit(e) {
            e.preventDefault();
            if (!selectedCategory) return;

            const amount = parseFloat(document.getElementById('amount-input').value);
            const note = document.getElementById('note-input').value;
            const dateValue = document.getElementById('transaction-date').value;

            if (isNaN(amount) || amount <= 0) {
                showToast('Please enter a valid amount', 'error');
                return;
            }

            const transaction = {
                category: selectedCategory.id,
                amount: amount,
                note: note,
                timestamp: new Date(dateValue).getTime(),
                type: 'expense'
            };

            try {
                if (editingTransactionId) {
                    await db.transactions.update(editingTransactionId, transaction);
                    showToast(`Updated expense`);
                } else {
                    await db.transactions.add(transaction);
                    showToast(`Added ${formatCurrency(amount)} to ${selectedCategory.name}`);
                }

                closeModal();
                updateDashboard();
                if (!document.getElementById('history-modal').classList.contains('hidden')) {
                    renderHistory();
                }
            } catch (err) {
                console.error(err);
                showToast('Error saving transaction', 'error');
            }
        }

        function openIncomeModal(existingTx = null) {
            const modal = document.getElementById('income-modal');
            modal.classList.remove('hidden');

            if (existingTx && existingTx.id) {
                document.getElementById('income-id').value = existingTx.id;
                document.getElementById('income-amount').value = existingTx.amount;
                document.getElementById('income-note').value = existingTx.note || '';
                document.getElementById('income-date').value = new Date(existingTx.timestamp).toISOString().split('T')[0];
            } else {
                document.getElementById('income-id').value = '';
                document.getElementById('income-amount').value = '';
                document.getElementById('income-note').value = '';
                document.getElementById('income-date').value = new Date().toISOString().split('T')[0];
            }
            document.getElementById('income-amount').focus();
        }

        async function handleIncomeSubmit(e) {
            e.preventDefault();
            const id = document.getElementById('income-id').value;
            const amount = parseFloat(document.getElementById('income-amount').value);
            const note = document.getElementById('income-note').value;
            const dateValue = document.getElementById('income-date').value;

            if (isNaN(amount) || amount <= 0) return;

            try {
                if (id) {
                    await db.transactions.update(parseInt(id), {
                        amount: amount,
                        note: note,
                        timestamp: new Date(dateValue).getTime()
                    });
                    showToast('Income Updated');
                } else {
                    await db.transactions.add({
                        category: 'income',
                        amount: amount,
                        note: note,
                        timestamp: new Date(dateValue).getTime(),
                        type: 'income'
                    });
                    showToast('Income Added');
                }

                document.getElementById('income-modal').classList.add('hidden');
                updateDashboard();
                if (!document.getElementById('history-modal').classList.contains('hidden')) {
                    renderHistory();
                }
            } catch (err) {
                console.error(err);
                showToast('Error saving income', 'error');
            }
        }

        function openSalaryModal() {
            document.getElementById('salary-modal').classList.remove('hidden');
        }

        async function saveSalary(e) {
            e.preventDefault();
            const newSalary = parseFloat(document.getElementById('salary-input').value);
            if (isNaN(newSalary)) return;

            await db.settings.put({ id: 1, key: 'salary', value: newSalary });
            currentSalary = newSalary;

            updateSalaryDisplay();
            updateDashboard();
            document.getElementById('salary-modal').classList.add('hidden');
            showToast('Salary Updated!');
        }

        async function openHistoryModal() {
            document.getElementById('history-modal').classList.remove('hidden');
            await renderHistory();
        }

        async function renderHistory() {
            const allTx = await db.transactions.reverse().toArray();
            const search = document.getElementById('search-history').value.toLowerCase();

            const tbody = document.getElementById('history-table-body');
            tbody.innerHTML = '';

            const filtered = allTx.filter(tx => {
                const isIncome = tx.type === 'income';
                const cat = isIncome ? { name: 'Income' } : categories.find(c => c.id === tx.category);
                const catName = cat ? cat.name.toLowerCase() : tx.category;
                const note = (tx.note || '').toLowerCase();
                return catName.includes(search) || note.includes(search);
            });

            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" class="p-4 text-center text-dark-600">No transactions found</td></tr>`;
                return;
            }

            filtered.forEach(tx => {
                const isIncome = tx.type === 'income';
                const cat = isIncome ? { name: 'Income', color: 'bg-accent-green' } : (categories.find(c => c.id === tx.category) || { name: tx.category, color: 'bg-gray-500' });
                const date = new Date(tx.timestamp);

                const row = document.createElement('tr');
                row.className = 'hover:bg-dark-700/50 transition-colors border-b border-dark-700 last:border-0';

                const amountDisplay = isIncome ? `<span class="text-accent-green font-bold">+${formatCurrency(tx.amount).replace('LKR', '')}</span>` : `<span class="text-white font-bold">-${formatCurrency(tx.amount).replace('LKR', '')}</span>`;

                row.innerHTML = `
                    <td class="p-4 text-dark-400 font-mono text-xs">
                        <div>${date.toLocaleDateString()}</div>
                        <div class="text-[10px] opacity-60">${date.toLocaleTimeString()}</div>
                    </td>
                    <td class="p-4">
                        <span class="inline-flex items-center gap-2 px-2 py-1 rounded-md bg-dark-900 border border-dark-600 text-xs font-medium text-gray-300">
                           ${cat.name}
                        </span>
                    </td>
                    <td class="p-4 text-gray-400 text-xs italic">${tx.note || '-'}</td>
                    <td class="p-4 text-right">${amountDisplay}</td>
                    <td class="p-4 text-center">
                        <button onclick="editTransaction(${tx.id})" class="text-dark-600 hover:text-accent-blue transition-colors mr-3" title="Edit">
                            <i class="fas fa-edit"></i>
                        </button>
                        <button onclick="deleteTransaction(${tx.id})" class="text-dark-600 hover:text-accent-red transition-colors" title="Delete">
                            <i class="fas fa-trash"></i>
                        </button>
                    </td>
                `;
                tbody.appendChild(row);
            });
        }

        async function deleteTransaction(id) {
            if (confirm('Are you sure you want to delete this transaction?')) {
                await db.transactions.delete(id);
                renderHistory();
                updateDashboard();
                showToast('Transaction Deleted');
            }
        }

        async function resetData() {
            if (confirm('WARNING: This will delete ALL transactions! Are you sure?')) {
                await db.transactions.clear();
                updateDashboard();
                showToast('All Data Reset', 'error');
            }
        }

        async function openAnalyticsModal() {
            document.getElementById('analytics-modal').classList.remove('hidden');
            await renderAnalytics();
        }

        async function renderAnalytics() {
            const allTx = await db.transactions.toArray();
            const expenses = allTx.filter(tx => tx.type !== 'income');
            const categoryTotals = {};
            let totalSpent = 0;

            expenses.forEach(tx => {
                if (!categoryTotals[tx.category]) categoryTotals[tx.category] = 0;
                categoryTotals[tx.category] += tx.amount;
                totalSpent += tx.amount;
            });

            const labels = [];
            const data = [];
            const backgroundColors = [];

            Object.keys(categoryTotals)
                .sort((a, b) => categoryTotals[b] - categoryTotals[a])
                .forEach(catId => {
                    const cat = categories.find(c => c.id === catId) || { name: catId, color: 'bg-gray-500' };
                    labels.push(cat.name);
                    data.push(categoryTotals[catId]);

                    const colorMap = {
                        'bg-accent-green': '#9ece6a',
                        'bg-accent-blue': '#7aa2f7',
                        'bg-accent-purple': '#bb9af7',
                        'bg-gray-500': '#565f89'
                    };
                    backgroundColors.push(colorMap[cat.color] || '#565f89');
                });

            if (expenseChart) {
                expenseChart.destroy();
            }

            const ctx = document.getElementById('expenseChart').getContext('2d');
            expenseChart = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: labels,
                    datasets: [{
                        data: data,
                        backgroundColor: backgroundColors,
                        borderWidth: 0
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                color: '#a9b1d6',
                                font: { family: 'Outfit', size: 12 }
                            }
                        }
                    }
                }
            });

            const legendEl = document.getElementById('analytics-legend');
            legendEl.innerHTML = labels.map((label, i) => `
                <div class="flex justify-between items-center text-sm">
                    <div class="flex items-center gap-2">
                        <span class="w-3 h-3 rounded-full" style="background-color: ${backgroundColors[i]}"></span>
                        <span class="text-gray-300">${label}</span>
                    </div>
                    <span class="font-bold text-white">${formatCurrency(data[i])}</span>
                </div>
            `).join('');
        }

        function formatCurrency(amount) {
            return 'LKR ' + amount.toLocaleString('en-US', { minimumFractionDigits: 0, maximumFractionDigits: 2 });
        }

        function showToast(message, type = 'success') {
            const toast = document.getElementById('toast');
            const msg = document.getElementById('toast-message');
            const icon = toast.querySelector('i');

            msg.textContent = message;

            if (type === 'error') {
                toast.className = 'fixed bottom-6 right-6 z-50 transform transition-all duration-300 bg-accent-red text-white px-6 py-3 rounded-xl shadow-lg font-bold flex items-center gap-2';
                icon.className = 'fas fa-exclamation-circle';
            } else {
                toast.className = 'fixed bottom-6 right-6 z-50 transform transition-all duration-300 bg-accent-green text-dark-900 px-6 py-3 rounded-xl shadow-lg font-bold flex items-center gap-2';
                icon.className = 'fas fa-check-circle';
            }

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-20', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 3000);
        }
    </script>

    <!-- 
    Documentation / Instructions (instruction.md content)
    -------------------------------------------------------
    # Project Overview
    A fast, browser-based personal finance management system. Storing all data locally using Dexie.js.

    ## Income Management
    * Salary Input: Set monthly starting salary.
    * Balance Tracking: Total Salary + Extra Income - Total Expenses.

    ## Expense Categories
    * Essential: Foods, Home, Dialog Internet, Finance, Loan.
    * Transport: Fuel, Bike Repair, Travelling.
    * Lifestyle: Alcohol, Cigarettes, Indoor Cricket, Online Purchase, Movie/TV Streaming.

    ## Technical Stack
    * HTML5, Tailwind CSS, JavaScript (ES6+), Dexie.js, Chart.js.
    -->

</body>

</html>
