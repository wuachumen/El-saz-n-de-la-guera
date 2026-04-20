```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>El Sazón de la Güera</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <style>
        /* Estilos de barra de desplazamiento para modo oscuro */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #1f2937; }
        ::-webkit-scrollbar-thumb { background: #ea580c; border-radius: 4px; }
        
        .watermark-bg {
            background-image: repeating-linear-gradient(
                45deg,
                transparent, transparent 40px,
                rgba(234, 88, 12, 0.05) 40px,
                rgba(234, 88, 12, 0.05) 80px
            );
        }
        .fade-in { animation: fadeIn 0.4s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        /* Borde del ticket (este siempre blanco para la foto) */
        .ticket-edge {
            background-image: radial-gradient(circle at 10px 0, transparent 10px, white 11px);
            background-size: 20px 20px;
            background-repeat: repeat-x;
            height: 20px;
            width: 100%;
            position: absolute;
            top: -20px;
            left: 0;
            transform: rotate(180deg);
        }
    </style>
</head>
<body class="bg-black text-white font-sans h-screen flex flex-col overflow-hidden">

    <!-- PANTALLA DE ACCESO (MODO OSCURO) -->
    <div id="auth-screen" class="fixed inset-0 bg-black z-[100] flex flex-col justify-center items-center p-4">
        <div class="bg-gray-900 border border-orange-500 p-8 rounded-3xl shadow-2xl text-center max-w-sm w-full fade-in relative overflow-hidden">
            <!-- Brillo de fondo -->
            <div class="absolute top-0 left-1/2 transform -translate-x-1/2 w-32 h-32 bg-orange-600 rounded-full blur-[80px] opacity-30"></div>
            
            <div class="mb-6 flex flex-col items-center relative z-10">
                <div class="w-24 h-24 bg-black rounded-full flex items-center justify-center border-4 border-orange-500 mb-4 shadow-[0_0_15px_rgba(234,88,12,0.5)]">
                    <i class="fa-solid fa-utensils text-4xl text-orange-500"></i>
                </div>
                <h2 class="text-3xl font-black text-white uppercase tracking-tight">El Sazón</h2>
                <p class="text-orange-500 font-bold text-xl leading-none tracking-wide">De la Güera</p>
                <div class="w-16 h-1.5 bg-orange-500 mt-3 rounded-full"></div>
            </div>

            <div class="space-y-4 relative z-10">
                <div class="text-left">
                    <label class="text-xs font-bold text-gray-400 uppercase ml-1">Llave de acceso</label>
                    <div class="relative mt-1">
                        <input type="password" id="pin-input" placeholder="••••••" class="w-full border-2 border-gray-700 rounded-xl p-4 text-center text-3xl tracking-[0.3em] focus:outline-none focus:border-orange-500 transition-all bg-black text-orange-500 font-black" maxlength="6">
                        <div class="absolute inset-y-0 left-4 flex items-center pointer-events-none">
                            <i class="fa-solid fa-key text-gray-500 text-lg"></i>
                        </div>
                    </div>
                </div>
                <p id="pin-error" class="text-red-400 text-sm hidden font-bold bg-red-900/30 border border-red-800 p-2 rounded-lg">
                    <i class="fa-solid fa-circle-exclamation mr-1"></i> Llave incorrecta
                </p>
                <button onclick="checkPin()" class="w-full bg-orange-600 text-white font-black py-4 rounded-xl hover:bg-orange-700 transition-all active:scale-95 text-lg uppercase tracking-wider shadow-[0_0_15px_rgba(234,88,12,0.4)]">
                    Ingresar al Sistema
                </button>
            </div>
            <p class="mt-8 text-[10px] text-gray-500 uppercase tracking-widest font-bold relative z-10">Sistema Interno</p>
        </div>
    </div>

    <!-- CUERPO DE LA APLICACIÓN -->
    <div id="app-content" class="hidden h-full flex flex-col">
        <!-- Header -->
        <header class="bg-black border-b-2 border-orange-600 text-white p-4 shadow-md flex justify-between items-center z-10 relative">
            <div>
                <h1 class="text-lg font-black uppercase tracking-tighter leading-none text-orange-500"><i class="fa-solid fa-utensils mr-1"></i> EL SAZÓN DE LA GÜERA</h1>
                <div class="flex items-center gap-1.5 mt-1.5">
                    <div class="w-2.5 h-2.5 rounded-full bg-green-500 border border-black shadow-[0_0_8px_#22c55e]"></div>
                    <p class="text-[9px] text-gray-400 font-bold uppercase tracking-widest leading-none">Memoria Local Activa</p>
                </div>
            </div>
            <div class="flex gap-2">
                <button onclick="switchTab('tables')" class="p-2.5 bg-gray-800 border border-gray-700 rounded-lg text-orange-500 transition" id="tab-btn-tables">
                    <i class="fa-solid fa-chair text-lg"></i>
                </button>
                <button onclick="switchTab('menu')" class="p-2.5 bg-gray-800 border border-gray-700 rounded-lg text-orange-500 transition" id="tab-btn-menu">
                    <i class="fa-solid fa-book-open text-lg"></i>
                </button>
                <button onclick="switchTab('history')" class="p-2.5 bg-gray-800 border border-gray-700 rounded-lg text-orange-500 transition" id="tab-btn-history">
                    <i class="fa-solid fa-cash-register text-lg"></i>
                </button>
            </div>
        </header>

        <!-- Main Content -->
        <main class="flex-1 overflow-y-auto relative p-4 watermark-bg bg-gray-900">
            
            <!-- VISTA: MESAS -->
            <section id="view-tables" class="h-full fade-in">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-black text-white uppercase tracking-tight">Mesas Activas</h2>
                    <button onclick="openModal('modal-add-table')" class="bg-orange-600 text-white px-5 py-2.5 rounded-xl shadow-[0_0_10px_rgba(234,88,12,0.4)] active:scale-95 transition font-black uppercase text-xs flex items-center gap-2">
                        <i class="fa-solid fa-plus"></i> Nueva
                    </button>
                </div>
                <div id="tables-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
                <div id="empty-tables-msg" class="hidden flex flex-col items-center justify-center h-64 text-gray-500">
                    <div class="w-20 h-20 bg-gray-800 rounded-full flex items-center justify-center mb-4 border border-gray-700"><i class="fa-solid fa-utensils text-4xl text-gray-600"></i></div>
                    <p class="font-black uppercase text-sm tracking-wide text-gray-400">No hay mesas activas</p>
                </div>
            </section>

            <!-- VISTA: DETALLE DE MESA -->
            <section id="view-table-detail" class="hidden h-full flex flex-col fade-in">
                <div class="flex justify-between items-center mb-4 bg-gray-800 p-4 rounded-2xl border-l-8 border-orange-500 shadow-lg shadow-black">
                    <div class="flex items-center">
                        <button onclick="closeTableDetail()" class="text-orange-500 hover:text-orange-400 mr-4 active:scale-90 transition">
                            <i class="fa-solid fa-circle-chevron-left text-3xl"></i>
                        </button>
                        <div>
                            <span class="text-xl font-black text-white uppercase block leading-none tracking-tight" id="detail-customer-name">Cliente</span>
                            <span class="text-[10px] text-gray-400 font-bold uppercase mt-1 block" id="detail-open-time">--:--</span>
                        </div>
                    </div>
                    <div class="text-right">
                        <p class="text-[10px] text-gray-400 font-bold uppercase mb-1">Total a cobrar</p>
                        <p class="text-2xl font-black text-green-400 leading-none" id="detail-total-amount">$0.00</p>
                    </div>
                </div>

                <div class="bg-gray-800 p-3 rounded-2xl mb-4 flex gap-2 border border-gray-700 items-center">
                    <select id="select-product" class="flex-1 border-0 bg-gray-900 rounded-xl p-3 font-black text-sm uppercase text-white focus:ring-2 focus:ring-orange-500 truncate"></select>
                    <button onclick="addOrderToCurrentTable()" class="bg-orange-600 text-white w-12 h-12 rounded-xl shadow-[0_0_10px_rgba(234,88,12,0.4)] flex items-center justify-center active:scale-90 transition">
                        <i class="fa-solid fa-plus text-xl"></i>
                    </button>
                </div>

                <div class="flex-1 bg-gray-800 rounded-2xl overflow-hidden flex flex-col border border-gray-700 shadow-lg shadow-black">
                    <div class="bg-gray-900 p-3 flex justify-between border-b border-gray-700 items-center">
                        <h3 class="font-black text-[10px] uppercase text-gray-400 tracking-widest">Lista de Consumo</h3>
                        <span class="bg-orange-900/50 text-orange-500 border border-orange-700/50 text-[9px] font-black px-2 py-1 rounded uppercase" id="detail-item-count">0 items</span>
                    </div>
                    <div class="flex-1 overflow-y-auto p-2" id="orders-container"></div>
                </div>

                <div class="mt-4">
                    <button onclick="openCloseTableModal()" class="w-full bg-orange-600 text-white py-4 rounded-2xl shadow-[0_0_15px_rgba(234,88,12,0.4)] font-black text-lg uppercase tracking-wider transition-all active:scale-95 flex items-center justify-center gap-2">
                        <i class="fa-solid fa-file-invoice-dollar"></i> Cerrar Cuenta
                    </button>
                </div>
            </section>

            <!-- VISTA: MENÚ -->
            <section id="view-menu" class="hidden h-full fade-in">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-black text-white uppercase tracking-tight">Menú</h2>
                    <span class="bg-green-900/30 border border-green-800 text-green-400 text-[10px] font-black px-3 py-1.5 rounded-xl flex items-center gap-1 uppercase tracking-wider">
                        <i class="fa-solid fa-microchip"></i> Memoria
                    </span>
                </div>

                <div class="bg-gray-800 p-5 rounded-2xl mb-6 border-t-4 border-orange-500 shadow-lg shadow-black">
                    <h3 class="font-black text-xs uppercase text-orange-500 mb-3 tracking-widest">Agregar Producto</h3>
                    <form id="form-add-product" onsubmit="handleProductSubmit(event)" class="space-y-3">
                        <div class="grid grid-cols-2 gap-3">
                            <input type="text" id="prod-id" placeholder="ID (Ej: C1)" required class="w-full border border-gray-600 p-3 rounded-xl focus:border-orange-500 font-black uppercase text-sm bg-gray-900 text-white">
                            <input type="number" id="prod-price" placeholder="PRECIO $" step="0.01" required class="w-full border border-gray-600 p-3 rounded-xl focus:border-orange-500 font-black text-sm bg-gray-900 text-white">
                        </div>
                        <input type="text" id="prod-desc" placeholder="NOMBRE DEL PRODUCTO" required class="w-full border border-gray-600 p-3 rounded-xl focus:border-orange-500 font-black uppercase text-sm bg-gray-900 text-white">
                        <button type="submit" class="w-full bg-orange-600 text-white py-3 rounded-xl font-black uppercase text-sm tracking-wider active:scale-95 shadow-md flex items-center justify-center gap-2">
                            <i class="fa-solid fa-save"></i> Añadir a la lista
                        </button>
                    </form>
                </div>

                <div class="bg-gray-800 rounded-2xl overflow-hidden border border-gray-700 shadow-lg shadow-black">
                    <table class="min-w-full divide-y divide-gray-700">
                        <thead class="bg-gray-900">
                            <tr>
                                <th class="px-4 py-3 text-left text-[10px] font-black text-gray-500 uppercase">Clave</th>
                                <th class="px-4 py-3 text-left text-[10px] font-black text-gray-500 uppercase">Producto</th>
                                <th class="px-4 py-3 text-right text-[10px] font-black text-gray-500 uppercase">Precio</th>
                                <th class="px-4 py-3 text-center text-[10px] font-black text-gray-500 uppercase"></th>
                            </tr>
                        </thead>
                        <tbody id="products-table-body" class="bg-gray-800 divide-y divide-gray-700 text-gray-200"></tbody>
                    </table>
                </div>
            </section>

            <!-- VISTA: HISTORIAL -->
            <section id="view-history" class="hidden h-full flex flex-col fade-in">
                <div class="flex justify-between items-center mb-4">
                    <h2 class="text-2xl font-black text-white uppercase tracking-tight">Historial</h2>
                    <button onclick="promptClearHistory()" class="text-red-400 font-black text-[10px] bg-red-900/20 border border-red-800 px-3 py-1.5 rounded-lg uppercase tracking-wider flex items-center gap-1 active:scale-95">
                        <i class="fa-solid fa-trash-can"></i> Borrar
                    </button>
                </div>

                <div class="bg-gray-800 rounded-2xl mb-4 p-5 border-t-8 border-orange-500 shadow-lg shadow-black">
                    <h3 class="font-black text-white text-sm uppercase mb-4 tracking-tighter flex items-center border-b border-gray-700 pb-3">
                        <i class="fa-solid fa-cash-register text-orange-500 mr-2"></i> Corte de Caja
                    </h3>
                    
                    <div class="overflow-x-auto">
                        <table class="min-w-full text-sm mb-6">
                            <tbody id="history-summary-body" class="text-gray-300 font-bold uppercase text-xs"></tbody>
                        </table>
                    </div>
                    
                    <div class="bg-gray-900 border border-gray-700 p-4 rounded-xl flex justify-between items-center">
                        <span class="text-[10px] text-orange-500 font-black uppercase tracking-widest bg-gray-800 border border-orange-900/50 px-2 py-1 rounded" id="history-total-items">0 Arts</span>
                        <div class="text-right">
                            <span class="text-[10px] text-gray-400 font-black uppercase block mb-1">Caja Real</span>
                            <span class="text-3xl font-black text-green-400 leading-none" id="history-grand-total">$0.00</span>
                        </div>
                    </div>
                </div>

                <h3 class="font-black text-xs uppercase text-orange-500 mb-2 mt-2 tracking-widest">Tickets Guardados</h3>
                <div class="flex-1 overflow-y-auto space-y-3 pb-4" id="closed-notes-container"></div>
            </section>

        </main>
    </div>

    <!-- MODALES (OSCUROS) -->

    <!-- Modal Nueva Mesa -->
    <div id="modal-add-table" class="fixed inset-0 bg-black/80 hidden flex justify-center items-center z-[110] backdrop-blur-sm">
        <div class="bg-gray-900 border border-gray-700 rounded-3xl p-6 w-11/12 max-w-sm shadow-2xl">
            <h3 class="text-xl font-black uppercase mb-4 text-white">Identificar Mesa</h3>
            <input type="text" id="input-customer-name" placeholder="Ej: Juan, Barra..." class="w-full border border-gray-600 p-4 rounded-xl mb-6 font-black uppercase bg-black text-white focus:outline-none focus:border-orange-500">
            <div class="flex gap-3">
                <button onclick="closeModal('modal-add-table')" class="flex-1 py-3 text-gray-400 bg-gray-800 rounded-xl font-black uppercase text-xs active:scale-95">Cancelar</button>
                <button onclick="createNewTable()" class="flex-1 bg-orange-600 text-white rounded-xl py-3 font-black uppercase text-xs shadow-[0_0_10px_rgba(234,88,12,0.4)] active:scale-95">Abrir</button>
            </div>
        </div>
    </div>

    <!-- Modal Cerrar Cuenta -->
    <div id="modal-close-table" class="fixed inset-0 bg-black/80 hidden flex justify-center items-center z-[110] backdrop-blur-sm">
        <div class="bg-gray-900 border border-gray-700 rounded-3xl p-6 w-11/12 max-w-sm shadow-2xl text-center">
            <h3 class="text-xl font-black uppercase mb-1 text-white">Finalizar Cuenta</h3>
            <p class="text-gray-400 font-bold text-[10px] uppercase mb-4 tracking-widest">¿Cómo paga el cliente?</p>
            <div class="space-y-3">
                <button onclick="processCloseTable('PAGADO')" class="w-full bg-green-600 text-white py-4 rounded-2xl font-black uppercase text-sm shadow-[0_0_10px_rgba(22,163,74,0.3)] active:scale-95"><i class="fa-solid fa-check-circle"></i> Pagado Completo</button>
                <button onclick="openPartialPaymentModal()" class="w-full bg-blue-600 text-white py-4 rounded-2xl font-black uppercase text-sm shadow-[0_0_10px_rgba(37,99,235,0.3)] active:scale-95"><i class="fa-solid fa-clock"></i> Deja a Cuenta</button>
                <button onclick="processCloseTable('SIN PAGAR')" class="w-full bg-red-600 text-white py-4 rounded-2xl font-black uppercase text-sm shadow-[0_0_10px_rgba(220,38,38,0.3)] active:scale-95"><i class="fa-solid fa-times-circle"></i> Sin Pagar</button>
            </div>
            <button onclick="closeModal('modal-close-table')" class="mt-6 text-gray-500 font-black uppercase text-[10px] py-2 px-6 bg-gray-800 rounded-full active:scale-95">Cancelar</button>
        </div>
    </div>

    <!-- Modal Pago Parcial -->
    <div id="modal-partial-payment" class="fixed inset-0 bg-black/80 hidden flex justify-center items-center z-[115] backdrop-blur-sm">
        <div class="bg-gray-900 border border-gray-700 rounded-3xl p-6 w-11/12 max-w-sm shadow-2xl text-center">
            <h3 class="text-xl font-black uppercase mb-2 text-white">Monto Recibido</h3>
            <p class="text-gray-400 font-bold text-xs mb-4">Total a cobrar: <span id="partial-total-display" class="text-orange-500 font-black"></span></p>
            <input type="number" id="input-partial-amount" placeholder="$ 0.00" class="w-full border border-gray-600 p-4 rounded-xl mb-6 font-black text-center text-2xl text-white bg-black focus:border-blue-500 focus:outline-none">
            <div class="flex gap-3">
                <button onclick="closeModal('modal-partial-payment'); openModal('modal-close-table');" class="flex-1 py-3 text-gray-400 bg-gray-800 rounded-xl font-black uppercase text-xs active:scale-95">Atrás</button>
                <button onclick="confirmPartialPayment()" class="flex-1 bg-blue-600 text-white rounded-xl py-3 font-black uppercase text-xs active:scale-95 shadow-[0_0_10px_rgba(37,99,235,0.4)]">Confirmar</button>
            </div>
        </div>
    </div>

    <!-- Modal Ver Ticket (ZONA DE FOTO SIEMPRE BLANCA PARA SIMULAR PAPEL) -->
    <div id="modal-ticket" class="fixed inset-0 bg-black/90 hidden flex justify-center items-center z-[120] backdrop-blur-sm overflow-y-auto py-10">
        <div class="w-11/12 max-w-sm relative mx-auto">
            
            <!-- ESTA ZONA BLANCA ES LA QUE SE DESCARGA COMO IMAGEN -->
            <div id="ticket-capture-area" class="bg-white p-6 shadow-2xl relative text-black">
                <div class="ticket-edge"></div>
                <div class="text-center border-b-2 border-dashed border-gray-400 pb-4 mb-4">
                    <h2 class="text-2xl font-black uppercase tracking-tighter text-black">EL SAZÓN</h2>
                    <h3 class="text-lg font-bold uppercase text-gray-800">DE LA GÜERA</h3>
                    <p class="text-[10px] text-gray-600 font-bold mt-2" id="ticket-date">--/--/----</p>
                </div>
                <div class="mb-4 text-xs font-bold uppercase text-gray-900 space-y-1">
                    <p class="flex justify-between"><span>Mesa:</span> <span id="ticket-customer" class="font-black"></span></p>
                    <p class="flex justify-between"><span>Estado:</span> <span id="ticket-status" class="font-black"></span></p>
                </div>
                <table class="w-full text-[10px] font-bold text-gray-900 mb-4 uppercase">
                    <tbody id="ticket-items"></tbody>
                </table>
                <div class="border-t-2 border-dashed border-gray-400 pt-4 mb-2">
                    <div class="flex justify-between items-center text-sm font-bold"><span>Consumo</span><span id="ticket-subtotal">$0.00</span></div>
                    <div id="ticket-paid-row" class="flex justify-between items-center text-sm font-bold hidden"><span>Abonado</span><span id="ticket-paid-amount">$0.00</span></div>
                    <div class="flex justify-between items-center mt-2">
                        <span class="text-lg font-black uppercase" id="ticket-final-label">Total</span>
                        <span class="text-2xl font-black" id="ticket-total">$0.00</span>
                    </div>
                </div>
            </div>
            
            <div class="mt-4 flex flex-col gap-3">
                <button onclick="downloadTicketImage()" class="w-full bg-orange-600 text-white py-4 rounded-xl font-black uppercase text-xs shadow-[0_0_15px_rgba(234,88,12,0.4)] active:scale-95"><i class="fa-solid fa-download"></i> Descargar Ticket JPG</button>
                <button id="btn-settle-debt" onclick="confirmSettleDebt()" class="w-full bg-blue-600 text-white py-4 rounded-xl font-black uppercase text-xs shadow-[0_0_10px_rgba(37,99,235,0.4)] hidden active:scale-95"><i class="fa-solid fa-hand-holding-dollar"></i> Liquidar Deuda</button>
                <button onclick="closeModal('modal-ticket')" class="w-full bg-gray-800 border border-gray-700 text-white py-3 rounded-xl font-black uppercase text-xs active:scale-95">Cerrar</button>
            </div>
        </div>
    </div>

    <!-- Modal Mensaje y Confirmación (Oscuros) -->
    <div id="modal-message" class="fixed inset-0 bg-black/80 hidden flex justify-center items-center z-[150] backdrop-blur-sm">
        <div class="bg-gray-900 border border-gray-700 rounded-3xl p-6 w-10/12 max-w-xs shadow-2xl text-center">
            <h3 id="msg-title" class="font-black uppercase text-white text-lg mb-2"></h3>
            <p id="msg-text" class="text-gray-400 mb-6 font-bold uppercase text-[10px]"></p>
            <button onclick="closeModal('modal-message')" class="w-full bg-orange-600 text-white py-3 rounded-xl font-black uppercase text-xs active:scale-95">Entendido</button>
        </div>
    </div>
    <div id="modal-confirm" class="fixed inset-0 bg-black/80 hidden flex justify-center items-center z-[160] backdrop-blur-sm">
        <div class="bg-gray-900 border border-gray-700 rounded-3xl p-6 w-10/12 max-w-xs shadow-2xl text-center">
            <h3 id="confirm-title" class="font-black uppercase text-white text-lg mb-2"></h3>
            <p id="confirm-text" class="text-gray-400 mb-6 font-bold uppercase text-[10px]"></p>
            <div class="flex gap-3">
                <button onclick="closeModal('modal-confirm')" class="flex-1 bg-gray-800 text-gray-400 rounded-xl py-3 font-black uppercase text-xs active:scale-95">Cancelar</button>
                <button id="btn-confirm-yes" onclick="executeConfirm()" class="flex-1 bg-orange-600 text-white rounded-xl py-3 font-black uppercase text-xs active:scale-95">Sí, Confirmar</button>
            </div>
        </div>
    </div>

    <!-- SCRIPT (100% OFFLINE Y LOCAL) -->
    <script>
        const SafeStorage = {
            get: (key) => localStorage.getItem(key),
            set: (key, val) => localStorage.setItem(key, val)
        };

        window.products = []; window.tables = []; window.historyNotes = [];
        window.currentTableId = null; window.currentViewedTicketId = null; window.pendingConfirmAction = null; 
        const SECRET_PIN = "140571";

        window.formatCurrency = (amount) => '$' + parseFloat(amount).toFixed(2);
        window.openModal = (id) => document.getElementById(id).classList.remove('hidden');
        window.closeModal = (id) => document.getElementById(id).classList.add('hidden');
        window.showMessage = (title, text) => { document.getElementById('msg-title').innerText = title; document.getElementById('msg-text').innerText = text; window.openModal('modal-message'); };
        window.askConfirm = (title, text, cb) => { document.getElementById('confirm-title').innerText = title; document.getElementById('confirm-text').innerText = text; window.pendingConfirmAction = cb; window.openModal('modal-confirm'); };
        window.executeConfirm = () => { if (window.pendingConfirmAction) window.pendingConfirmAction(); window.closeModal('modal-confirm'); };
        
        window.switchTab = function(tab) {
            ['view-tables', 'view-table-detail', 'view-menu', 'view-history'].forEach(id => document.getElementById(id).classList.add('hidden'));
            ['tab-btn-tables', 'tab-btn-menu', 'tab-btn-history'].forEach(id => {
                document.getElementById(id).classList.remove('bg-orange-900', 'border-orange-500');
                document.getElementById(id).classList.add('bg-gray-800');
            });
            document.getElementById('view-' + tab).classList.remove('hidden');
            const btn = document.getElementById('tab-btn-' + tab);
            btn.classList.remove('bg-gray-800');
            btn.classList.add('bg-orange-900', 'border-orange-500');
            
            if(tab === 'tables') window.renderTables(); if(tab === 'menu') window.renderMenu(); if(tab === 'history') window.renderHistory();
        };

        window.checkPin = function() {
            const input = document.getElementById('pin-input').value;
            if(input === SECRET_PIN) {
                document.getElementById('auth-screen').classList.add('hidden');
                document.getElementById('app-content').classList.remove('hidden');
                window.loadLocalData(); 
            } else {
                document.getElementById('pin-error').classList.remove('hidden'); document.getElementById('pin-input').value = '';
            }
        };

        window.loadLocalData = function() {
            window.products = JSON.parse(SafeStorage.get('sg_prod_v3') || '[{"id":"C12","desc":"CERVEZA 1.2L","price":70}]');
            window.tables = JSON.parse(SafeStorage.get('sg_tab_v3') || '[]');
            window.historyNotes = JSON.parse(SafeStorage.get('sg_hist_v3') || '[]');
            window.switchTab('tables'); window.updateProductSelects();
        };

        window.saveLocalData = function() {
            SafeStorage.set('sg_prod_v3', JSON.stringify(window.products));
            SafeStorage.set('sg_tab_v3', JSON.stringify(window.tables));
            SafeStorage.set('sg_hist_v3', JSON.stringify(window.historyNotes));
        };

        window.renderTables = function() {
            const container = document.getElementById('tables-container'); container.innerHTML = '';
            document.getElementById('empty-tables-msg').classList.toggle('hidden', window.tables.length > 0);
            window.tables.forEach(t => {
                const total = t.orders.reduce((s, o) => s + o.price, 0);
                container.innerHTML += `<div onclick="openTableDetail('${t.id}')" class="bg-gray-800 p-5 rounded-2xl shadow-[0_4px_15px_rgba(0,0,0,0.5)] border-l-8 border-orange-500 cursor-pointer active:scale-95"><h3 class="text-xl font-black uppercase text-white">${t.customer}</h3><p class="text-green-400 font-black text-lg">${window.formatCurrency(total)}</p></div>`;
            });
        };

        window.createNewTable = function() {
            const name = document.getElementById('input-customer-name').value;
            if(!name) return window.showMessage("Error", "Ingresa un nombre");
            const newId = Date.now().toString();
            window.tables.push({ id: newId, customer: name, startTime: new Date().toISOString(), orders: [] });
            window.saveLocalData(); document.getElementById('input-customer-name').value = '';
            window.closeModal('modal-add-table'); window.openTableDetail(newId);
        };

        window.openTableDetail = function(id) {
            window.currentTableId = id; const t = window.tables.find(x => x.id === id);
            document.getElementById('view-tables').classList.add('hidden'); document.getElementById('view-table-detail').classList.remove('hidden');
            document.getElementById('detail-customer-name').innerText = t.customer; window.renderOrders();
        };

        window.closeTableDetail = () => { window.currentTableId = null; window.switchTab('tables'); };

        window.renderOrders = function() {
            const t = window.tables.find(x => x.id === window.currentTableId);
            const c = document.getElementById('orders-container'); c.innerHTML = ''; let tot = 0;
            if(t.orders.length === 0) c.innerHTML = '<p class="text-center text-gray-500 font-bold uppercase text-[10px] mt-6">Sin consumos</p>';
            t.orders.forEach((o, i) => {
                tot += o.price;
                c.innerHTML += `<div class="flex justify-between py-3 border-b border-gray-700"><p class="text-xs font-black uppercase text-white">${o.desc}</p><div class="flex items-center gap-3"><span class="font-black text-white">${window.formatCurrency(o.price)}</span><button onclick="removeOrder(${i})" class="text-red-400 bg-red-900/30 p-2 rounded-lg"><i class="fa-solid fa-trash"></i></button></div></div>`;
            });
            document.getElementById('detail-total-amount').innerText = window.formatCurrency(tot);
            document.getElementById('detail-item-count').innerText = `${t.orders.length} items`;
        };

        window.addOrderToCurrentTable = function() {
            const id = document.getElementById('select-product').value;
            const p = window.products.find(x => x.id === id); const t = window.tables.find(x => x.id === window.currentTableId);
            if(p && t) { t.orders.push({...p, timestamp: new Date().toISOString()}); window.saveLocalData(); window.renderOrders(); }
        };
        window.removeOrder = function(i) { window.tables.find(t => t.id === window.currentTableId).orders.splice(i, 1); window.saveLocalData(); window.renderOrders(); };

        window.openCloseTableModal = () => {
            const t = window.tables.find(x => x.id === window.currentTableId);
            if (!t || t.orders.length === 0) return window.showMessage("Error", "Mesa vacía.");
            window.openModal('modal-close-table');
        };

        window.openPartialPaymentModal = () => {
            const t = window.tables.find(x => x.id === window.currentTableId);
            document.getElementById('partial-total-display').innerText = window.formatCurrency(t.orders.reduce((s,o)=>s+o.price, 0));
            window.closeModal('modal-close-table'); window.openModal('modal-partial-payment');
        };

        window.confirmPartialPayment = function() {
            const v = parseFloat(document.getElementById('input-partial-amount').value);
            const tot = window.tables.find(t => t.id === window.currentTableId).orders.reduce((s,o)=>s+o.price, 0);
            if(isNaN(v) || v < 0) return window.showMessage("Error", "Monto inválido.");
            if(v >= tot) window.processCloseTable('PAGADO', tot); else window.processCloseTable('A CUENTA', v);
            window.closeModal('modal-partial-payment');
        };

        window.processCloseTable = function(status, customPaid = null) {
            const t = window.tables.find(x => x.id === window.currentTableId);
            const tot = t.orders.reduce((s,o)=>s+o.price, 0);
            let paid = status === 'PAGADO' ? tot : (status === 'SIN PAGAR' ? 0 : customPaid);
            const sum = {}; t.orders.forEach(o => { if(sum[o.desc]){sum[o.desc].q++; sum[o.desc].t+=o.price;} else sum[o.desc]={q:1, t:o.price}; });
            
            window.historyNotes.unshift({ id: t.id, customer: t.customer, time: new Date().toISOString(), status: status, items: sum, total: tot, amountPaid: paid });
            window.tables = window.tables.filter(x => x.id !== t.id);
            window.saveLocalData(); window.closeModal('modal-close-table'); window.closeTableDetail();
        };

        window.renderHistory = function() {
            const b = document.getElementById('history-summary-body'); const c = document.getElementById('closed-notes-container');
            b.innerHTML = ''; c.innerHTML = ''; let gTot = 0; let gArts = 0; const gl = {};
            
            if(window.historyNotes.length === 0) c.innerHTML = '<p class="text-center text-gray-500 font-bold uppercase text-[10px] mt-4">Sin registros</p>';

            window.historyNotes.forEach(n => {
                let pd = n.amountPaid !== undefined ? n.amountPaid : (n.status === 'PAGADO' ? n.total : 0);
                if(n.status !== 'SIN PAGAR') {
                    for(let k in n.items) { if(gl[k]){gl[k].q+=n.items[k].q; gl[k].t+=n.items[k].t;} else gl[k]={q:n.items[k].q, t:n.items[k].t}; gArts+=n.items[k].q; }
                }
                gTot += pd;
                const col = n.status==='PAGADO'?'text-green-500 bg-green-900/30 border border-green-800':(n.status==='A CUENTA'?'text-blue-400 bg-blue-900/30 border border-blue-800':'text-red-400 bg-red-900/30 border border-red-800');
                const montoStr = n.status === 'A CUENTA' ? `Abono: ${window.formatCurrency(pd)}` : window.formatCurrency(n.total);
                
                c.innerHTML += `<div onclick="viewTicket('${n.id}')" class="bg-gray-800 border border-gray-700 p-4 rounded-xl flex justify-between shadow-lg cursor-pointer"><div class="uppercase"><p class="font-black text-white">${n.customer}</p><p class="text-[9px] ${col} font-black px-2 py-0.5 rounded mt-1 inline-block">${n.status}</p></div><div class="text-right"><p class="font-black text-lg text-white">${montoStr}</p><p class="text-[9px] text-gray-400">Total: ${window.formatCurrency(n.total)}</p></div></div>`;
            });
            for(let k in gl) b.innerHTML += `<tr><td class="py-2 font-black text-white">${gl[k].q}</td><td class="py-2 text-[10px] text-gray-300">${k}</td><td class="py-2 text-right font-black text-green-400">${window.formatCurrency(gl[k].t)}</td></tr>`;
            document.getElementById('history-grand-total').innerText = window.formatCurrency(gTot);
            document.getElementById('history-total-items').innerText = gArts + " Arts";
        };

        window.viewTicket = function(id) {
            window.currentViewedTicketId = id; const n = window.historyNotes.find(x => x.id === id);
            document.getElementById('ticket-customer').innerText = n.customer; 
            document.getElementById('ticket-status').innerText = n.status;
            document.getElementById('ticket-date').innerText = new Date(n.time).toLocaleString();
            
            const tb = document.getElementById('ticket-items'); tb.innerHTML = '';
            for(let k in n.items) tb.innerHTML += `<tr><td class="text-center py-1">${n.items[k].q}</td><td>${k}</td><td class="text-right">${window.formatCurrency(n.items[k].t)}</td></tr>`;
            
            let pd = n.amountPaid !== undefined ? n.amountPaid : (n.status === 'PAGADO' ? n.total : 0);
            document.getElementById('ticket-subtotal').innerText = window.formatCurrency(n.total);
            
            if(n.status === 'A CUENTA' || n.status === 'SIN PAGAR') {
                if(n.status === 'A CUENTA') {
                    document.getElementById('ticket-paid-row').classList.remove('hidden');
                    document.getElementById('ticket-paid-amount').innerText = window.formatCurrency(pd);
                } else {
                    document.getElementById('ticket-paid-row').classList.add('hidden');
                }
                document.getElementById('ticket-final-label').innerText = "Deuda Restante";
                document.getElementById('ticket-total').innerText = window.formatCurrency(n.total - pd);
                document.getElementById('btn-settle-debt').classList.remove('hidden');
            } else {
                document.getElementById('ticket-paid-row').classList.add('hidden');
                document.getElementById('ticket-final-label').innerText = "Total Pagado";
                document.getElementById('ticket-total').innerText = window.formatCurrency(n.total);
                document.getElementById('btn-settle-debt').classList.add('hidden');
            }
            window.openModal('modal-ticket');
        };

        window.confirmSettleDebt = function() {
            window.askConfirm("Liquidar", "¿El cliente pagó el resto?", () => {
                const n = window.historyNotes.find(x => x.id === window.currentViewedTicketId);
                n.status = 'PAGADO'; n.amountPaid = n.total; window.saveLocalData(); window.renderHistory(); window.closeModal('modal-ticket');
            });
        };

        window.downloadTicketImage = async function() {
            const el = document.getElementById('ticket-capture-area');
            const canvas = await html2canvas(el, { scale: 2, backgroundColor: "#fff" });
            const link = document.createElement('a'); link.download = `Ticket.jpg`; link.href = canvas.toDataURL('image/jpeg', 0.9); link.click();
        };

        window.promptClearHistory = () => window.askConfirm("Borrar Todo", "¿Limpiar historial completo?", () => { window.historyNotes = []; window.saveLocalData(); window.renderHistory(); });

        window.handleProductSubmit = function(e) {
            e.preventDefault();
            window.products.push({ id: document.getElementById('prod-id').value.toUpperCase(), desc: document.getElementById('prod-desc').value.toUpperCase(), price: parseFloat(document.getElementById('prod-price').value) });
            window.saveLocalData(); e.target.reset(); window.renderMenu();
        };

        window.renderMenu = function() {
            const b = document.getElementById('products-table-body'); b.innerHTML = '';
            window.products.forEach((p, i) => b.innerHTML += `<tr><td class="py-3 text-[10px] font-black">${p.id}</td><td class="text-[10px]">${p.desc}</td><td class="text-right font-black text-white">${window.formatCurrency(p.price)}</td><td class="text-center"><button onclick="promptDeleteProduct(${i})" class="text-red-400 bg-red-900/30 p-2 rounded-lg"><i class="fa-solid fa-trash"></i></button></td></tr>`);
            window.updateProductSelects();
        };

        window.promptDeleteProduct = (i) => window.askConfirm("Eliminar", "¿Quitar del menú?", () => { window.products.splice(i, 1); window.saveLocalData(); window.renderMenu(); });
        
        window.updateProductSelects = function() {
            const s = document.getElementById('select-product'); s.innerHTML = '<option value="" disabled selected>-- SELECCIONAR --</option>';
            window.products.forEach(p => s.innerHTML += `<option value="${p.id}">${p.desc}</option>`);
        };
    </script>
</body>
</html>


```
