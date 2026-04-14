<!DOCTYPE html>  
<html lang="id">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Jadwal Harian Pasha Putra</title>  
    <!-- Tailwind CSS untuk Styling -->  
    <script src="https://cdn.tailwindcss.com"></script>  
    <!-- Google Fonts: Quicksand untuk kesan lucu dan aesthetic -->  
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">  
    <!-- Lucide Icons -->  
    <script src="https://unpkg.com/lucide@latest"></script>  
      
    <script>  
        // Konfigurasi warna kustom Tailwind untuk tema soft  
        tailwind.config = {  
            theme: {  
                extend: {  
                    fontFamily: {  
                        sans: ['Quicksand', 'sans-serif'],  
                    },  
                    colors: {  
                        soft: {  
                            bg: '#FAF6F0',  
                            pink: '#FFD1DC',  
                            blue: '#D4E2D4',  
                            purple: '#E2D5F8',  
                            yellow: '#FEF0C5',  
                            text: '#5A4A42'  
                        }  
                    }  
                }  
            }  
        }  
    </script>  
    <style>  
        body {  
            background-color: #FAF6F0;  
            background-image: radial-gradient(#FFD1DC 1px, transparent 1px);  
            background-size: 20px 20px;  
            color: #5A4A42;  
        }  
        /* Custom Scrollbar */  
        ::-webkit-scrollbar {  
            width: 6px;  
        }  
        ::-webkit-scrollbar-track {  
            background: transparent;  
        }  
        ::-webkit-scrollbar-thumb {  
            background: #FFD1DC;  
            border-radius: 10px;  
        }  
        /* Animasi coret untuk task selesai */  
        .task-done {  
            text-decoration: line-through;  
            opacity: 0.6;  
        }  
        .hide-scrollbar::-webkit-scrollbar {  
            display: none;  
        }  
    </style>  
</head>  
<body class="min-h-screen flex justify-center items-start pt-8 pb-12 px-4 selection:bg-pink-200">  
  
    <!-- Main App Container -->  
    <div class="w-full max-w-md bg-white rounded-[2rem] shadow-xl overflow-hidden border-4 border-white/50 backdrop-blur-sm relative z-10">  
          
        <!-- Header Section -->  
        <div class="bg-gradient-to-br from-pink-100 via-purple-100 to-blue-100 p-8 text-center relative overflow-hidden">  
            <!-- Dekorasi background -->  
            <div class="absolute top-0 left-0 w-full h-full opacity-30 pointer-events-none">  
                <i data-lucide="sparkles" class="absolute top-4 left-4 text-pink-400 w-6 h-6"></i>  
                <i data-lucide="star" class="absolute bottom-4 right-6 text-yellow-400 w-5 h-5"></i>  
            </div>  
  
            <div class="relative z-10">  
                <img src="https://api.dicebear.com/7.x/notionists/svg?seed=Pasha&backgroundColor=transparent" alt="Avatar Pasha" class="w-20 h-20 mx-auto bg-white rounded-full p-1 shadow-sm mb-3 border-2 border-pink-200">  
                <h1 class="text-2xl font-bold text-gray-800 mb-1 tracking-tight">Halo, Pasha Putra! ✨</h1>  
                <p class="text-sm text-gray-600 font-medium" id="greeting-text">Semangat jalani harimu!</p>  
                  
                <div class="mt-4 inline-flex items-center gap-2 bg-white/70 backdrop-blur-md px-4 py-2 rounded-full text-sm font-semibold text-pink-600 shadow-sm">  
                    <i data-lucide="calendar" class="w-4 h-4"></i>  
                    <span id="current-date">Memuat tanggal...</span>  
                </div>  
            </div>  
        </div>  
  
        <!-- Form Tambah Kegiatan -->  
        <div class="p-6 bg-white border-b border-gray-100">  
            <h2 class="text-sm font-bold text-gray-400 uppercase tracking-wider mb-3 flex items-center gap-2">  
                <i data-lucide="plus-circle" class="w-4 h-4"></i> Tambah Kegiatan  
            </h2>  
            <form id="task-form" class="space-y-3">  
                <div class="flex gap-2">  
                    <input type="time" id="task-time" required class="bg-gray-50 border border-gray-200 text-gray-700 rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-pink-300 transition-all">  
                    <input type="text" id="task-name" placeholder="Mau ngapain hari ini?" required class="flex-1 bg-gray-50 border border-gray-200 text-gray-700 rounded-xl px-4 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-pink-300 transition-all placeholder:text-gray-400">  
                </div>  
                <div class="flex gap-2">  
                    <select id="task-category" class="flex-1 bg-gray-50 border border-gray-200 text-gray-700 rounded-xl px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-pink-300 transition-all appearance-none cursor-pointer">  
                        <option value="rutinitas">🔄 Rutinitas</option>  
                        <option value="hobi">🎨 Hobi</option>  
                        <option value="belajar">📚 Belajar</option>  
                        <option value="santai">☕ Waktu Santai</option>  
                        <option value="penting">⭐ Penting</option>  
                    </select>  
                    <button type="submit" class="bg-pink-400 hover:bg-pink-500 text-white rounded-xl px-5 py-2 font-semibold transition-all transform hover:scale-105 active:scale-95 shadow-md shadow-pink-200 flex items-center gap-1">  
                        <i data-lucide="send" class="w-4 h-4"></i> Simpan  
                    </button>  
                </div>  
            </form>  
        </div>  
  
        <!-- Daftar Kegiatan -->  
        <div class="p-6">  
            <div class="flex justify-between items-end mb-4">  
                <h2 class="text-lg font-bold text-gray-800 flex items-center gap-2">  
                    <i data-lucide="list-todo" class="w-5 h-5 text-pink-400"></i> Jadwal Hari Ini  
                </h2>  
                <span id="task-counter" class="text-xs font-semibold bg-pink-100 text-pink-600 px-2 py-1 rounded-full">0/0 Selesai</span>  
            </div>  
  
            <!-- List Container -->  
            <div id="task-list" class="space-y-3 max-h-[350px] overflow-y-auto hide-scrollbar pb-2">  
                <!-- Tasks will be injected here via JavaScript -->  
            </div>  
  
            <!-- Empty State -->  
            <div id="empty-state" class="hidden flex-col items-center justify-center py-10 text-center">  
                <img src="https://api.dicebear.com/7.x/fun-emoji/svg?seed=PashaRelax&backgroundColor=transparent" alt="Relax" class="w-24 h-24 mb-3 opacity-80">  
                <p class="text-gray-500 font-medium">Yeay, jadwal kosong!</p>  
                <p class="text-sm text-gray-400">Waktunya bersantai atau tambahkan kegiatan baru.</p>  
            </div>  
        </div>  
    </div>  
  
    <script>  
        // Data Kategori untuk Styling  
        const categoryStyles = {  
            'rutinitas': 'bg-blue-50 text-blue-600 border-blue-100',  
            'hobi': 'bg-purple-50 text-purple-600 border-purple-100',  
            'belajar': 'bg-yellow-50 text-yellow-600 border-yellow-100',  
            'santai': 'bg-green-50 text-green-600 border-green-100',  
            'penting': 'bg-red-50 text-red-600 border-red-100'  
        };  
  
        const categoryIcons = {  
            'rutinitas': '🔄',  
            'hobi': '🎨',  
            'belajar': '📚',  
            'santai': '☕',  
            'penting': '⭐'  
        };  
  
        // Inisialisasi State dari LocalStorage  
        let tasks = JSON.parse(localStorage.getItem('pasha_schedule')) || [  
            // Data dummy jika kosong  
            { id: 1, time: '05:00', name: 'Bangun Pagi & Ibadah', category: 'rutinitas', completed: false },  
            { id: 2, time: '16:00', name: 'Main Game / Olahraga', category: 'hobi', completed: false }  
        ];  
  
        // Elemen DOM  
        const taskForm = document.getElementById('task-form');  
        const taskList = document.getElementById('task-list');  
        const emptyState = document.getElementById('empty-state');  
        const taskCounter = document.getElementById('task-counter');  
        const dateDisplay = document.getElementById('current-date');  
        const greetingDisplay = document.getElementById('greeting-text');  
  
        // Setup Tanggal & Waktu  
        function setupDateAndGreeting() {  
            const now = new Date();  
            const options = { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' };  
            dateDisplay.textContent = now.toLocaleDateString('id-ID', options);  
  
            const hour = now.getHours();  
            let greeting = 'Semangat jalani harimu!';  
            if (hour >= 5 && hour < 12) greeting = 'Selamat Pagi, semangat beraktivitas! 🌅';  
            else if (hour >= 12 && hour < 15) greeting = 'Selamat Siang, jangan lupa makan! ☀️';  
            else if (hour >= 15 && hour < 18) greeting = 'Selamat Sore, waktunya bersantai! ☕';  
            else greeting = 'Selamat Malam, selamat istirahat! 🌙';  
              
            greetingDisplay.textContent = greeting;  
        }  
  
        // Render Tugas  
        function renderTasks() {  
            taskList.innerHTML = '';  
              
            // Sort by time  
            tasks.sort((a, b) => a.time.localeCompare(b.time));  
  
            let completedCount = 0;  
  
            if (tasks.length === 0) {  
                emptyState.classList.remove('hidden');  
                taskList.classList.add('hidden');  
            } else {  
                emptyState.classList.add('hidden');  
                taskList.classList.remove('hidden');  
  
                tasks.forEach(task => {  
                    if (task.completed) completedCount++;  
  
                    const taskEl = document.createElement('div');  
                    taskEl.className = `group flex items-center justify-between p-3 rounded-2xl border transition-all duration-300 hover:shadow-md ${task.completed ? 'bg-gray-50 border-gray-100' : 'bg-white border-pink-100'}`;  
                      
                    const catStyle = categoryStyles[task.category];  
                    const catIcon = categoryIcons[task.category];  
  
                    taskEl.innerHTML = `  
                        <div class="flex items-center gap-3 overflow-hidden">  
                            <button onclick="toggleTask(${task.id})" class="flex-shrink-0 w-6 h-6 rounded-full border-2 flex items-center justify-center transition-colors ${task.completed ? 'bg-pink-400 border-pink-400 text-white' : 'border-gray-300 hover:border-pink-300 text-transparent'}">  
                                <i data-lucide="check" class="w-4 h-4"></i>  
                            </button>  
                            <div class="flex flex-col ${task.completed ? 'task-done' : ''}">  
                                <span class="text-sm font-bold text-gray-800 truncate">${task.name}</span>  
                                <div class="flex items-center gap-2 mt-1">  
                                    <span class="text-xs font-semibold text-gray-500 flex items-center gap-1">  
                                        <i data-lucide="clock" class="w-3 h-3"></i> ${task.time}  
                                    </span>  
                                    <span class="text-[10px] font-bold px-2 py-0.5 rounded-full border ${catStyle}">  
                                        ${catIcon} ${task.category.charAt(0).toUpperCase() + task.category.slice(1)}  
                                    </span>  
                                </div>  
                            </div>  
                        </div>  
                        <button onclick="deleteTask(${task.id})" class="text-gray-300 hover:text-red-500 hover:bg-red-50 p-2 rounded-xl transition-colors opacity-0 group-hover:opacity-100 focus:opacity-100">  
                            <i data-lucide="trash-2" class="w-4 h-4"></i>  
                        </button>  
                    `;  
                    taskList.appendChild(taskEl);  
                });  
            }  
  
            taskCounter.textContent = `${completedCount}/${tasks.length} Selesai`;  
            lucide.createIcons(); // Re-initialize icons for newly added elements  
            saveData();  
        }  
  
        // Tambah Tugas  
        taskForm.addEventListener('submit', (e) => {  
            e.preventDefault();  
            const timeInput = document.getElementById('task-time').value;  
            const nameInput = document.getElementById('task-name').value;  
            const catInput = document.getElementById('task-category').value;  
  
            const newTask = {  
                id: Date.now(),  
                time: timeInput,  
                name: nameInput,  
                category: catInput,  
                completed: false  
            };  
  
            tasks.push(newTask);  
              
            // Reset form  
            document.getElementById('task-name').value = '';  
              
            // Render ulang  
            renderTasks();  
        });  
  
        // Toggle Selesai/Belum  
        window.toggleTask = (id) => {  
            const task = tasks.find(t => t.id === id);  
            if (task) {  
                task.completed = !task.completed;  
                renderTasks();  
            }  
        };  
  
        // Hapus Tugas  
        window.deleteTask = (id) => {  
            // Animasi penghapusan bisa ditambahkan di sini, tapi untuk simplicity kita langsung hapus  
            tasks = tasks.filter(t => t.id !== id);  
            renderTasks();  
        };  
  
        // Simpan ke LocalStorage  
        function saveData() {  
            localStorage.setItem('pasha_schedule', JSON.stringify(tasks));  
        }  
  
        // Inisialisasi Aplikasi  
        setupDateAndGreeting();  
        renderTasks();  
        lucide.createIcons();  
  
        // Update jam/sapaan setiap menit  
        setInterval(setupDateAndGreeting, 60000);  
  
    </script>  
</body>  
</html>  
