<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>UFACTORY // Global Shipping Order Tracker &amp; Operations Portal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
        },
      },
    };
    </script>
    <style>
        .wf-grid-bg {
            background-color: #f8fafc;
            background-image: radial-gradient(#cbd5e1 0.8px, transparent 0.8px);
            background-size: 22px 22px;
        }

        .wf-scroll::-webkit-scrollbar { width: 6px; height: 6px; }
        .wf-scroll::-webkit-scrollbar-track { background: #f1f5f9; }
        .wf-scroll::-webkit-scrollbar-thumb {
            background: linear-gradient(180deg, #94a3b8 0%, #64748b 100%);
            border-radius: 9999px;
        }

        .uf-orange {
            background: linear-gradient(135deg, #ff7a18 0%, #f97316 50%, #ea580c 100%);
            box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.45), 0 4px 14px -2px rgba(234, 88, 12, 0.45);
        }
        .uf-orange:hover {
            background: linear-gradient(135deg, #ff8c38 0%, #fb923c 50%, #ea580c 100%);
            box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.6), 0 6px 18px -2px rgba(249, 115, 22, 0.55);
        }
        .uf-orange-soft {
            background: linear-gradient(135deg, #fff7ed 0%, #ffedd5 100%);
            box-shadow: 0 2px 10px -3px rgba(234, 88, 12, 0.18);
        }
        .uf-dark-banner {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 65%, #334155 100%);
        }
        .gloss-gray {
            background: linear-gradient(180deg, #ffffff 0%, #f8fafc 55%, #e2e8f0 100%);
            box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.95), 0 1px 3px rgba(15, 23, 42, 0.06);
        }
        .gloss-gray:hover {
            background: linear-gradient(180deg, #ffffff 0%, #f1f5f9 55%, #cbd5e1 100%);
        }
    </style>
</head>
<body class="wf-grid-bg text-slate-900 font-sans min-h-screen flex flex-col antialiased">

    <!-- ==================== TOP NAVIGATION BAR ==================== -->
    <header class="bg-slate-950 text-white border-b-2 border-orange-500 sticky top-0 z-30 shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between py-3 gap-3">
                <div class="flex flex-wrap items-center justify-between gap-4">
                    <div class="flex items-center gap-3">
                        <div class="uf-orange w-10 h-10 rounded-lg text-white flex items-center justify-center font-mono font-extrabold text-sm tracking-tight">
                            UF
                        </div>
                        <div>
                            <div class="flex items-center gap-2">
                                <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-white">
                                    UFACTORY <span class="font-mono font-normal text-orange-400">//</span> Shipping Portal
                                </h1>
                                <span id="header-order-count" class="hidden sm:inline-block font-mono text-[10px] uppercase tracking-wider px-2 py-0.5 rounded bg-orange-500/20 border border-orange-400/50 text-orange-300 font-semibold">
                                    Live Sheet Sync
                                </span>
                            </div>
                            <p class="text-xs text-slate-400 font-mono">Shenzhen HQ &rarr; UFACTORY U.S. (NYC) &rarr; Customer Delivery</p>
                        </div>
                    </div>

                    <div class="hidden xl:flex items-center gap-3 px-3 py-1.5 rounded-lg bg-slate-900 border border-slate-700 font-mono text-[11px] text-slate-300">
                        <span class="flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-orange-500 inline-block animate-pulse"></span>
                            Shenzhen HQ: <strong id="clock-sz" class="text-white">--:--</strong>
                        </span>
                        <span class="text-slate-600">|</span>
                        <span>UFACTORY U.S. (NYC): <strong id="clock-us" class="text-white">--:--</strong></span>
                    </div>
                </div>

                <nav class="flex flex-wrap items-center gap-2" aria-label="Portal Views">
                    <button id="tab-customer" type="button" onclick="switchView('customer')" class="nav-tab flex items-center gap-2 px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg border transition-all cursor-pointer">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M5 8h14M5 8a2 2 0 110-4h14a2 2 0 110 4M5 8v10a2 2 0 002 2h10a2 2 0 002-2V8m-9 4h4" />
                        </svg>
                        <span>Shipping Order Tracker</span>
                    </button>

                    <button id="tab-admin" type="button" onclick="switchView('admin')" class="nav-tab flex items-center gap-2 px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg border transition-all cursor-pointer">
                        <svg id="nav-admin-lock-icon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                        </svg>
                        <span>Owner / Admin Control</span>
                        <span id="nav-alert-badge" class="hidden uf-orange ml-0.5 inline-flex items-center justify-center px-1.5 py-0.5 text-[11px] font-mono font-bold rounded-full text-white">
                            2
                        </span>
                    </button>

                    <button id="tab-faq" type="button" onclick="switchView('faq')" class="nav-tab flex items-center gap-2 px-3.5 py-2 text-xs sm:text-sm font-semibold rounded-lg border transition-all cursor-pointer">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                        </svg>
                        <span>Shipping FAQ</span>
                    </button>
                </nav>
            </div>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

        <!-- ================================================================ -->
        <!-- SECTION 1: DEDICATED SHIPPING ORDER TRACKER                      -->
        <!-- ================================================================ -->
        <section id="view-customer" class="space-y-6">

            <!-- Search Bar + Status Filter Pills -->
            <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 shadow-sm space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                    <div>
                        <h2 class="text-sm font-bold text-slate-900">Track Any UFACTORY Shipping Order</h2>
                        <p class="text-xs text-slate-500">Orders ship from Shenzhen HQ &rarr; UFACTORY U.S. (262 W 38th Street #607, New York, NY 10018) &rarr; Customer. Search by UF Order #, Serial #, Courier AWB, Control Box SN, Carton #, or Product.</p>
                    </div>
                    <span class="font-mono text-[11px] text-orange-600 font-semibold shrink-0">Support: support@ufactory.cc</span>
                </div>

                <form id="order-search-form" onsubmit="handleOrderSearch(event)" class="flex flex-col sm:flex-row gap-3">
                    <div class="relative flex-1">
                        <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none text-slate-400">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                            </svg>
                        </div>
                        <input id="order-search-input"
                               type="text"
                               oninput="renderOrderDirectory()"
                               placeholder="Search Serial # (XI130510P67A69), UF Order # (S2026110006A), Courier Tracking # (385614423274)..."
                               class="w-full pl-10 pr-4 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-orange-500/40 focus:border-orange-500 font-mono text-slate-900" />
                    </div>
                    <button type="submit" class="uf-orange px-6 py-2.5 text-white text-sm font-bold rounded-lg transition-all cursor-pointer shrink-0">
                        Track Order
                    </button>
                </form>

                <!-- Status Filter Bar -->
                <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
                    <div id="status-filter-pills" class="flex flex-wrap items-center gap-2"></div>
                    <span id="directory-count-label" class="font-mono text-[11px] text-slate-500"></span>
                </div>
                <p id="search-error" class="hidden text-xs text-orange-600 font-semibold"></p>

                <!-- Dedicated Scrollable Shipping Orders Directory -->
                <div class="border border-slate-200 rounded-lg overflow-hidden">
                    <div class="max-h-56 overflow-y-auto wf-scroll">
                        <table class="w-full text-left border-collapse text-xs">
                            <thead class="sticky top-0 bg-slate-100 border-b border-slate-200 font-mono text-[10px] uppercase tracking-wider text-slate-600">
                                <tr>
                                    <th class="py-2 px-3">UF Order #</th>
                                    <th class="py-2 px-3">Serial # (Tracking)</th>
                                    <th class="py-2 px-3">Product</th>
                                    <th class="py-2 px-3">Courier &amp; AWB</th>
                                    <th class="py-2 px-3">Ship / NYC Recv</th>
                                    <th class="py-2 px-3 text-right">Status</th>
                                </tr>
                            </thead>
                            <tbody id="order-directory-tbody" class="divide-y divide-slate-100"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- Two-Column Tracker Detail + UFACTORY ai Chat -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

                <!-- LEFT COLUMN (7 cols): Full Shipment Details, U.S. Facility Status, Hardware Info, 6-Step Stepper & Log -->
                <div class="lg:col-span-7 space-y-5">
                    <div id="tracker-main-card" class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden transition-all">

                        <!-- Dark Standout Arrival Banner -->
                        <div class="uf-dark-banner text-white p-5 sm:p-6">
                            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-700/80">
                                <span class="font-mono text-xs text-slate-300" id="tracker-email">support@ufactory.cc</span>
                                <button type="button" onclick="copyOrderSummary()" class="inline-flex items-center gap-1.5 text-xs font-mono font-semibold text-orange-300 hover:text-white bg-slate-800/90 hover:bg-slate-700 px-3 py-1 rounded-md border border-slate-600 transition-all cursor-pointer">
                                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                                    </svg>
                                    Copy Shipping Summary
                                </button>
                            </div>

                            <div class="flex flex-col sm:flex-row sm:items-center gap-5">
                                <!-- Product Image -->
                                <div class="w-28 h-28 sm:w-32 sm:h-32 rounded-xl bg-white p-2 border-2 border-orange-500/80 shrink-0 flex items-center justify-center overflow-hidden shadow-md">
                                    <img id="tracker-product-img"
                                         src=""
                                         alt="UFACTORY Product"
                                         class="w-full h-full object-contain"
                                         onerror="this.style.display='none'; document.getElementById('tracker-img-fallback').classList.remove('hidden');" />
                                    <div id="tracker-img-fallback" class="hidden text-center px-1">
                                        <div class="font-mono text-[10px] font-bold text-orange-600 uppercase">UFACTORY</div>
                                        <div id="tracker-img-fallback-name" class="text-[11px] font-bold text-slate-800 leading-tight mt-0.5"></div>
                                    </div>
                                </div>

                                <!-- Order & Arrival Headline -->
                                <div class="flex-1 min-w-0">
                                    <div class="flex items-center gap-2.5 flex-wrap">
                                        <h2 id="tracker-order-id" class="text-xl sm:text-2xl font-mono font-extrabold text-white">#S2026110006A</h2>
                                        <span id="tracker-status-badge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold border"></span>
                                    </div>
                                    <p id="tracker-product-name" class="text-base font-bold text-orange-300 mt-1">UFACTORY Lite 6 Kit</p>
                                    <p id="tracker-route" class="text-xs text-slate-300 mt-0.5 font-mono leading-relaxed">Shenzhen HQ &rarr; UFACTORY U.S. (262 W 38th St #607, NY) &rarr; Customer</p>

                                    <!-- Expected Arrival & Serial Box -->
                                    <div class="mt-3.5 bg-slate-900/90 border border-orange-500/60 rounded-lg px-3.5 py-2.5 flex flex-wrap items-center justify-between gap-2">
                                        <div>
                                            <div class="font-mono text-[10px] uppercase tracking-wider text-orange-400 font-bold">Expected Arrival / Status Date</div>
                                            <div id="tracker-eta" class="text-sm sm:text-base font-mono font-extrabold text-white mt-0.5"></div>
                                        </div>
                                        <div class="text-right">
                                            <div class="font-mono text-[10px] uppercase text-slate-400">Serial # (Tracking)</div>
                                            <div id="tracker-serial-highlight" class="text-xs font-mono font-bold text-orange-300 mt-0.5"></div>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- Hardware & Manifest Telemetry Strip -->
                            <div class="mt-4 pt-3.5 border-t border-slate-700/80 grid grid-cols-2 sm:grid-cols-4 gap-2.5 text-[11px] font-mono">
                                <div class="bg-slate-900/70 rounded-md px-2.5 py-1.5 border border-slate-700/70">
                                    <div class="text-[9px] uppercase text-slate-400">Courier &amp; AWB</div>
                                    <div id="meta-courier-awb" class="text-white font-semibold truncate mt-0.5">—</div>
                                </div>
                                <div class="bg-slate-900/70 rounded-md px-2.5 py-1.5 border border-slate-700/70">
                                    <div class="text-[9px] uppercase text-slate-400">Control Box SN</div>
                                    <div id="meta-control-box" class="text-white font-semibold truncate mt-0.5">—</div>
                                </div>
                                <div class="bg-slate-900/70 rounded-md px-2.5 py-1.5 border border-slate-700/70">
                                    <div class="text-[9px] uppercase text-slate-400">Control Box IP</div>
                                    <div id="meta-ip" class="text-white font-semibold truncate mt-0.5">—</div>
                                </div>
                                <div class="bg-slate-900/70 rounded-md px-2.5 py-1.5 border border-slate-700/70">
                                    <div class="text-[9px] uppercase text-slate-400">Carton Box #</div>
                                    <div id="meta-carton" class="text-white font-semibold truncate mt-0.5">—</div>
                                </div>
                            </div>
                        </div>

                        <!-- Body Content -->
                        <div class="p-5 sm:p-6 space-y-6">
                            <!-- Conditional Delay / Issue Alert -->
                            <div id="tracker-delay-box" class="uf-orange-soft hidden border-l-4 border-orange-600 rounded-r-lg p-4">
                                <div class="flex items-start gap-3">
                                    <svg class="w-5 h-5 text-orange-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                                    </svg>
                                    <div>
                                        <h3 class="text-xs font-extrabold uppercase tracking-wider text-orange-900 font-mono">Shipment Notice &bull; Operations Alerted</h3>
                                        <p id="tracker-delay-reason" class="text-sm text-slate-800 mt-1"></p>
                                        <p class="text-xs text-orange-800 mt-1.5 font-semibold">
                                            Current Arrival / Resolution ETA: <span id="tracker-delay-eta" class="font-mono font-bold"></span>
                                        </p>
                                    </div>
                                </div>
                            </div>

                            <!-- UFACTORY U.S. Facility Handoff Card (Two-Leg Fulfillment Visibility) -->
                            <div id="us-hub-card" class="rounded-xl border-2 border-slate-200 bg-slate-50 p-4 space-y-3.5">
                                <div class="flex flex-wrap items-start justify-between gap-2">
                                    <div class="flex items-start gap-2.5">
                                        <div class="w-8 h-8 rounded-lg bg-slate-900 text-orange-400 flex items-center justify-center shrink-0 mt-0.5">
                                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                                            </svg>
                                        </div>
                                        <div>
                                            <div class="font-mono text-[10px] uppercase tracking-wider text-slate-500 font-bold">U.S. Distribution &amp; Intake Facility</div>
                                            <h3 class="text-xs sm:text-sm font-bold text-slate-900">UFACTORY America &bull; New York Hub</h3>
                                            <p class="text-xs font-mono text-slate-600 mt-0.5">262 W 38th Street #607, New York, NY 10018</p>
                                        </div>
                                    </div>
                                    <div class="flex flex-col items-end gap-1">
                                        <span id="us-hub-received-flag" class="inline-flex items-center px-2.5 py-1 rounded-full text-[11px] font-mono font-extrabold border"></span>
                                        <span id="us-hub-status-pill" class="inline-flex items-center px-2 py-0.5 rounded-full text-[10px] font-mono font-bold border"></span>
                                    </div>
                                </div>

                                <p id="us-hub-status-desc" class="text-xs text-slate-700 leading-relaxed"></p>

                                <!-- Visual Two-Leg Transit & Facility Check-In Flow -->
                                <div class="grid grid-cols-1 sm:grid-cols-5 gap-2 pt-1 text-[11px] items-center">
                                    <div id="hub-leg-cn" class="rounded-lg border px-2.5 py-2 bg-white">
                                        <div class="font-mono text-[9px] uppercase text-slate-400 font-bold">Origin</div>
                                        <div class="font-semibold text-slate-800 mt-0.5 truncate">Shenzhen HQ</div>
                                    </div>

                                    <div id="hub-transit-1" class="rounded-lg border px-2 py-2 text-center bg-white">
                                        <div class="font-mono text-[9px] uppercase font-bold">Transit 1</div>
                                        <div class="font-mono text-[10px] font-bold mt-0.5">CN &rarr; NYC</div>
                                    </div>

                                    <div id="hub-leg-us" class="rounded-lg border px-2.5 py-2 bg-white">
                                        <div class="font-mono text-[9px] uppercase text-orange-600 font-bold">U.S. Facility</div>
                                        <div class="font-semibold text-slate-900 mt-0.5 truncate">NYC (262 W 38th)</div>
                                    </div>

                                    <div id="hub-transit-2" class="rounded-lg border px-2 py-2 text-center bg-white">
                                        <div class="font-mono text-[9px] uppercase font-bold">Transit 2</div>
                                        <div class="font-mono text-[10px] font-bold mt-0.5">NYC &rarr; You</div>
                                    </div>

                                    <div id="hub-leg-cust" class="rounded-lg border px-2.5 py-2 bg-white">
                                        <div class="font-mono text-[9px] uppercase text-slate-400 font-bold">Destination</div>
                                        <div id="hub-leg-cust-dest" class="font-semibold text-slate-800 mt-0.5 truncate">Customer</div>
                                    </div>
                                </div>
                            </div>

                            <!-- 6-Step Shipping Progress -->
                            <div>
                                <div class="flex items-center justify-between mb-3.5">
                                    <h3 class="text-xs font-mono font-bold uppercase tracking-wider text-slate-600">End-to-End Shipping Milestones</h3>
                                    <span id="tracker-stage-counter" class="text-xs font-mono font-bold text-orange-600">Stage 3 of 6</span>
                                </div>
                                <div id="tracker-stepper" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5"></div>
                            </div>

                            <!-- Live Shipping & Customs Log -->
                            <div class="pt-5 border-t border-slate-200">
                                <div class="flex items-center justify-between mb-3">
                                    <h3 class="text-xs font-mono font-bold uppercase tracking-wider text-slate-600">Factory, U.S. Hub &amp; Courier Scan Log</h3>
                                    <span class="gloss-gray font-mono text-[10px] px-2 py-0.5 rounded border border-slate-300 text-slate-700 font-bold">SHEET SYNCED</span>
                                </div>
                                <ul id="tracker-updates-log" class="space-y-2.5"></ul>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- RIGHT COLUMN (5 cols): UFACTORY ai Shipping Support Chat -->
                <div class="lg:col-span-5">
                    <div class="bg-white border border-slate-200 rounded-xl shadow-sm flex flex-col overflow-hidden h-[680px]">
                        <div class="bg-slate-900 text-white p-4 border-b border-slate-800">
                            <div class="flex items-center justify-between gap-2">
                                <div class="flex items-center gap-2">
                                    <span class="uf-orange w-2.5 h-2.5 rounded-full inline-block animate-pulse"></span>
                                    <h3 class="text-sm font-bold tracking-tight">UFACTORY ai Shipping Support</h3>
                                </div>
                                <span class="uf-orange font-mono text-[10px] px-2 py-0.5 rounded text-white font-bold">
                                    LIVE SYNC
                                </span>
                            </div>

                            <div id="chat-sync-banner" class="mt-2.5 px-2.5 py-1.5 rounded-md bg-slate-800 border border-slate-700 text-xs font-mono flex items-center justify-between gap-2"></div>

                            <div class="mt-3 grid grid-cols-2 gap-1.5 bg-slate-800 p-1 rounded-lg border border-slate-700">
                                <button id="mode-btn-ai" type="button" onclick="setChatMode('ai')" class="py-1.5 px-2 text-xs font-semibold rounded-md transition-all cursor-pointer text-center">
                                    UFACTORY ai (24/7)
                                </button>
                                <button id="mode-btn-human" type="button" onclick="setChatMode('human')" class="py-1.5 px-2 text-xs font-semibold rounded-md transition-all cursor-pointer text-center">
                                    Human Agent
                                </button>
                            </div>
                        </div>

                        <div id="chat-messages" class="flex-1 p-4 overflow-y-auto space-y-3 bg-slate-50 wf-scroll"></div>

                        <div class="px-3.5 py-2.5 bg-white border-t border-slate-200">
                            <div class="font-mono text-[10px] uppercase tracking-wider text-slate-400 mb-1.5">Shipping Quick Prompts</div>
                            <div class="flex flex-wrap gap-1.5">
                                <button type="button" onclick="sendQuickReply('Has my order reached the UFACTORY U.S. facility in New York?')" class="gloss-gray text-xs px-2.5 py-1 rounded-full border border-slate-300 text-slate-700 hover:text-slate-900 cursor-pointer">
                                    U.S. Facility Status
                                </button>
                                <button type="button" onclick="sendQuickReply('When will my order arrive?')" class="gloss-gray text-xs px-2.5 py-1 rounded-full border border-slate-300 text-slate-700 hover:text-slate-900 cursor-pointer">
                                    Arrival date
                                </button>
                                <button type="button" onclick="sendQuickReply('Show serial, control box, and IP details')" class="gloss-gray text-xs px-2.5 py-1 rounded-full border border-slate-300 text-slate-700 hover:text-slate-900 cursor-pointer">
                                    Serial &amp; Hardware
                                </button>
                                <button type="button" onclick="sendQuickReply('What is my courier and carton number?')" class="gloss-gray text-xs px-2.5 py-1 rounded-full border border-slate-300 text-slate-700 hover:text-slate-900 cursor-pointer">
                                    Courier &amp; Carton
                                </button>
                                <button type="button" onclick="sendQuickReply('Connect to a Human Agent')" class="uf-orange text-xs px-2.5 py-1 rounded-full text-white font-semibold cursor-pointer">
                                    Human Agent
                                </button>
                            </div>
                        </div>

                        <form onsubmit="handleChatSubmit(event)" class="p-3 bg-white border-t border-slate-200 flex items-center gap-2">
                            <input id="chat-input"
                                   type="text"
                                   placeholder="Ask about NYC U.S. hub status, order #, serial #, IP, or courier..."
                                   class="flex-1 px-3 py-2 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-orange-500/40 focus:border-orange-500" />
                            <button type="submit" class="uf-orange px-4 py-2 text-white text-sm font-bold rounded-lg transition-all cursor-pointer shrink-0">
                                Send
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- SECTION 2: OWNER / ADMIN SHIPPING CONTROL (RESTRICTED ACCESS)    -->
        <!-- ================================================================ -->
        <section id="view-admin" class="hidden space-y-6">

            <!-- ADMIN LOGIN GATE -->
            <div id="admin-login-gate" class="max-w-md mx-auto my-8 bg-white border border-slate-200 rounded-2xl shadow-lg overflow-hidden">
                <div class="uf-dark-banner text-white p-6 text-center border-b-2 border-orange-500">
                    <div class="uf-orange w-12 h-12 rounded-xl mx-auto flex items-center justify-center mb-3">
                        <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                        </svg>
                    </div>
                    <h2 class="text-lg font-extrabold tracking-tight">UFACTORY Admin Access Only</h2>
                    <p class="text-xs text-slate-300 mt-1">Restricted to authorized UFACTORY shipping &amp; operations staff. Customers cannot access this panel.</p>
                </div>

                <form id="admin-login-form" onsubmit="handleAdminLogin(event)" class="p-6 space-y-4">
                    <div>
                        <label for="admin-login-email" class="block font-mono text-[11px] font-bold uppercase tracking-wider text-slate-600 mb-1.5">
                            Authorized Admin Email
                        </label>
                        <input id="admin-login-email" type="email" required autocomplete="username" placeholder="admin@ufactory.cc"
                               class="w-full px-3.5 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-orange-500/40 focus:border-orange-500 font-mono" />
                    </div>

                    <div>
                        <label for="admin-login-password" class="block font-mono text-[11px] font-bold uppercase tracking-wider text-slate-600 mb-1.5">
                            Password
                        </label>
                        <div class="relative">
                            <input id="admin-login-password" type="password" required autocomplete="current-password" placeholder="Enter admin password"
                                   class="w-full px-3.5 py-2.5 pr-16 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-orange-500/40 focus:border-orange-500 font-mono" />
                            <button type="button" onclick="toggleAdminPasswordVisibility()" id="toggle-pw-btn"
                                    class="absolute inset-y-0 right-0 px-3 text-xs font-mono font-semibold text-slate-500 hover:text-slate-800 cursor-pointer">
                                Show
                            </button>
                        </div>
                    </div>

                    <div id="admin-login-error" class="hidden p-3 rounded-lg bg-red-50 border border-red-200 text-xs text-red-700 font-semibold"></div>

                    <button type="submit" class="uf-orange w-full py-2.5 text-white text-sm font-bold rounded-lg transition-all cursor-pointer">
                        Sign In to Shipping Control
                    </button>

                    <div class="pt-3 border-t border-slate-100 text-center">
                        <button type="button" onclick="switchView('customer')" class="text-xs font-semibold text-slate-500 hover:text-orange-600 cursor-pointer">
                            &larr; Return to Shipping Order Tracker
                        </button>
                    </div>
                </form>
            </div>

            <!-- AUTHENTICATED ADMIN DASHBOARD CONTENT -->
            <div id="admin-dashboard-content" class="hidden space-y-6">
                <div class="bg-slate-900 text-white border border-slate-800 rounded-xl px-5 py-3 flex flex-wrap items-center justify-between gap-3 shadow-sm">
                    <div class="flex flex-wrap items-center gap-2.5 text-xs">
                        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 inline-block"></span>
                        <span class="font-mono text-slate-300">Authenticated Admin:</span>
                        <strong id="admin-session-email" class="font-mono text-orange-300">admin@ufactory.cc</strong>
                        <span class="text-slate-600 hidden sm:inline">|</span>
                        <span class="font-mono text-[11px] text-slate-400 hidden sm:inline">U.S. Hub: 262 W 38th St #607, NY 10018</span>
                    </div>
                    <button type="button" onclick="handleAdminLogout()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-mono font-semibold text-slate-200 hover:text-white transition-all cursor-pointer">
                        Sign Out &amp; Lock
                    </button>
                </div>

                <!-- KPI Summary Row -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm">
                        <div class="font-mono text-[11px] uppercase tracking-wider text-slate-500">Total Tracked Orders</div>
                        <div id="kpi-active-orders" class="text-2xl font-mono font-extrabold text-slate-900 mt-1">0</div>
                        <div class="text-xs text-slate-500 mt-1">Loaded from UFACTORY Sheet</div>
                    </div>

                    <div class="uf-orange-soft border border-orange-300 rounded-xl p-4 shadow-sm">
                        <div class="font-mono text-[11px] uppercase tracking-wider text-orange-800 font-bold">En Route to U.S. Hub</div>
                        <div id="kpi-ontheway-orders" class="text-2xl font-mono font-extrabold text-orange-600 mt-1">0</div>
                        <div class="text-xs text-slate-700 mt-1">Shenzhen &rarr; NYC Facility</div>
                    </div>

                    <div class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm">
                        <div class="font-mono text-[11px] uppercase tracking-wider text-slate-500">Pending Shipping</div>
                        <div id="kpi-pending-orders" class="text-2xl font-mono font-extrabold text-amber-600 mt-1">0</div>
                        <div class="text-xs text-slate-500 mt-1">Queued at Shenzhen HQ</div>
                    </div>

                    <div class="bg-slate-900 text-white border border-slate-800 rounded-xl p-4 shadow-sm">
                        <div class="font-mono text-[11px] uppercase tracking-wider text-orange-400">Open Alerts / Missing</div>
                        <div id="kpi-open-alerts" class="text-2xl font-mono font-extrabold text-white mt-1">2</div>
                        <div class="text-xs text-slate-400 mt-1">Escalations &amp; missing flags</div>
                    </div>
                </div>

                <!-- 1-Click Full Google Sheet Importer -->
                <div class="bg-white border border-slate-200 rounded-xl p-5 shadow-sm space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-3">
                        <div>
                            <h2 class="text-sm font-bold text-slate-900">Import Full Google Sheet (CSV / TSV)</h2>
                            <p class="text-xs text-slate-600">Export your Google Sheet as <strong>.csv</strong> or <strong>.tsv</strong> (File &rarr; Download) and upload it here to load all rows instantly.</p>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <label class="uf-orange px-3.5 py-2 text-white text-xs font-bold rounded-lg cursor-pointer">
                                Upload Sheet (.csv / .tsv)
                                <input id="sheet-file-input" type="file" accept=".csv,.tsv,.txt" onchange="handleSheetFileUpload(event)" class="hidden" />
                            </label>
                            <button type="button" onclick="resetToDefaultSheet()" class="gloss-gray px-3 py-2 text-slate-700 border border-slate-300 text-xs font-semibold rounded-lg cursor-pointer">
                                Reset to Built-In Sheet
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Shipping Order Editor Table -->
                <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
                    <div class="bg-slate-900 text-white px-5 py-4 flex flex-wrap items-center justify-between gap-3">
                        <div>
                            <h2 class="text-sm font-bold">Owner / Admin Shipping Order Manager</h2>
                            <p class="text-xs text-slate-300">Update any order's stage (Shenzhen HQ &rarr; NYC U.S. Facility &rarr; Customer), courier, Serial #, status, or ETA. Changes sync live to the Customer View.</p>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <input id="admin-search-input" type="text" oninput="renderAdmin()" placeholder="Filter orders..." class="px-3 py-1.5 text-xs bg-slate-800 border border-slate-700 rounded-lg text-white font-mono w-44" />
                            <button type="button" onclick="toggleNewOrderForm()" class="uf-orange px-3.5 py-1.5 text-white text-xs font-bold rounded-lg transition-all cursor-pointer">
                                + Add New Order
                            </button>
                        </div>
                    </div>

                    <!-- Create New Order Form -->
                    <form id="new-order-form" onsubmit="createNewOrder(event)" class="uf-orange-soft hidden p-4 border-b border-orange-200 grid grid-cols-1 sm:grid-cols-6 gap-2.5 text-xs">
                        <input id="new-order-id" type="text" placeholder="UF Order # (e.g. S2026120001A)" required class="px-2.5 py-2 bg-white border border-slate-300 rounded-lg font-mono" />
                        <select id="new-order-product" class="px-2.5 py-2 bg-white border border-slate-300 rounded-lg">
                            <option value="xArm 6 (AC)">xArm 6 (AC)</option>
                            <option value="UFACTORY Lite 6 Kit">UFACTORY Lite 6 Kit</option>
                            <option value="UFACTORY 850 (AC)">UFACTORY 850 (AC)</option>
                            <option value="xArm 7 (AC)">xArm 7 (AC)</option>
                            <option value="xArm 5 (AC)">xArm 5 (AC)</option>
                            <option value="xArm Gripper">xArm Gripper</option>
                        </select>
                        <input id="new-order-email" type="email" placeholder="Customer Email" value="sales@ufactory.cc" required class="px-2.5 py-2 bg-white border border-slate-300 rounded-lg" />
                        <input id="new-order-dest" type="text" placeholder="Final Customer Dest (e.g. Boston, MA)" required class="px-2.5 py-2 bg-white border border-slate-300 rounded-lg" />
                        <input id="new-order-tracking" type="text" placeholder="Serial # (e.g. XI130511P67A99)" required class="px-2.5 py-2 bg-white border border-slate-300 rounded-lg font-mono" />
                        <button type="submit" class="uf-orange px-3 py-2 text-white font-bold rounded-lg transition-all cursor-pointer">
                            Create &amp; Sync
                        </button>
                    </form>

                    <div class="overflow-x-auto max-h-[480px] overflow-y-auto wf-scroll">
                        <table class="w-full text-left border-collapse min-w-[960px]">
                            <thead class="sticky top-0 z-10">
                                <tr class="gloss-gray border-b border-slate-200 font-mono text-[11px] uppercase tracking-wider text-slate-600">
                                    <th class="py-3 px-4">UF Order &amp; Product</th>
                                    <th class="py-3 px-4">Shipping Stage (1&ndash;6)</th>
                                    <th class="py-3 px-4">Courier &amp; Serial # (Tracking)</th>
                                    <th class="py-3 px-4">Status</th>
                                    <th class="py-3 px-4">Expected Arrival / Hub Date</th>
                                    <th class="py-3 px-4 text-right">Sync</th>
                                </tr>
                            </thead>
                            <tbody id="admin-orders-tbody" class="divide-y divide-slate-200 text-sm"></tbody>
                        </table>
                    </div>
                </div>

                <!-- Incoming Customer Alerts & Human Agent Queue -->
                <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
                    <div class="gloss-gray px-5 py-4 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <h2 class="text-sm font-bold text-slate-900">Incoming Shipping Alerts &amp; Human Agent Queue</h2>
                            <p class="text-xs text-slate-600">Reply directly to push a live message into the customer's shipping chat.</p>
                        </div>
                        <span class="uf-orange font-mono text-[11px] px-2.5 py-1 rounded text-white font-bold">LIVE QUEUE</span>
                    </div>
                    <div id="admin-alerts-list" class="divide-y divide-slate-200"></div>
                </div>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- SECTION 3: SHIPPING FAQ & KNOWLEDGE BASE                         -->
        <!-- ================================================================ -->
        <section id="view-faq" class="hidden space-y-6">
            <div class="uf-dark-banner text-white rounded-xl p-5 flex flex-col md:flex-row md:items-center justify-between gap-4">
                <div>
                    <h2 class="text-base font-bold">UFACTORY Shipping, U.S. Hub &amp; Product FAQ</h2>
                    <p class="text-xs sm:text-sm text-slate-300 mt-1">
                        Indexed by UFACTORY ai to answer Shenzhen-to-NYC U.S. Hub shipping, customs clearance, and hardware questions 24/7. Direct help: <span class="text-orange-400 font-mono">support@ufactory.cc</span>.
                    </p>
                </div>
                <button type="button" onclick="switchView('customer')" class="uf-orange px-4 py-2 text-white text-xs font-bold rounded-lg transition-all cursor-pointer shrink-0">
                    Back to Shipping Tracker &rarr;
                </button>
            </div>

            <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 shadow-sm space-y-3">
                <input id="faq-search-input" type="text" oninput="renderFAQs()" placeholder="Search shipping FAQs (e.g., New York, 262 W 38th, U.S. facility, Shenzhen, Serial #, Lite 6)..."
                       class="w-full px-4 py-2.5 text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-orange-500/40 focus:border-orange-500" />
                <div id="faq-category-pills" class="flex flex-wrap gap-2"></div>
            </div>

            <div id="faq-list" class="space-y-3"></div>
        </section>

    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 mt-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs">
            <div class="font-mono font-semibold text-white text-center sm:text-left">
                UFACTORY Global Shipping Prototype &bull; <span class="text-orange-400">support@ufactory.cc</span>
                <div class="text-[11px] font-normal text-slate-400 mt-0.5">U.S. Facility: 262 W 38th Street #607, New York, NY 10018</div>
            </div>
            <div class="flex flex-wrap items-center justify-center gap-x-4 gap-y-1">
                <span><strong class="text-white">Dristi and Tatium</strong> &mdash; Project Managers</span>
                <span class="text-orange-500">&bull;</span>
                <span><strong class="text-white">Annalee</strong> &mdash; Lead Designer</span>
                <span class="text-orange-500">&bull;</span>
                <span><strong class="text-white">Zahir</strong> &mdash; Lead Developer</span>
                <span class="text-orange-500">&bull;</span>
                <span><strong class="text-white">Elisabeth</strong> &mdash; Researcher</span>
            </div>
        </div>
    </footer>

    <!-- ==================== TOAST ==================== -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ==================== JAVASCRIPT ==================== -->
    <script>
    const ADMIN_CREDENTIALS = {
      email: 'admin@ufactory.cc',
      password: 'UFACTORY2026!',
    };

    const US_FACILITY = {
      name: 'UFACTORY U.S. Facility',
      address: '262 W 38th Street #607, New York, NY 10018',
      short: '262 W 38th St #607, New York, NY 10018',
    };

    const PRODUCT_IMAGES = {
      xarm6: 'https://media.licdn.com/dms/image/v2/D4D05AQHNGP-wDWVt0g/feedshare-thumbnail_720_1280/feedshare-thumbnail_720_1280/0/1724923953154?e=2147483647&v=beta&t=iyf6khZIC7Y4a6pwJJEJ6Bv4a7OZc9AVASvgylPdJSc',
      lite6: 'https://eu.robotshop.com/cdn/shop/files/xarm6-lite-kit-01a.webp?v=1762949799&width=1024',
      xarm7: 'https://top3dshop.com/image/catalog/products/robots/ufactory/xarm_7/ufactory_xarm_7_image_9.jpg',
      uarm: 'https://whatro.bot/_astro/main.DvnGB6Fn_BqUlL.webp',
    };

    function getProductImage(productName) {
      const p = (productName || '').toLowerCase();
      if (p.includes('lite 6') || p.includes('gripper lite')) return PRODUCT_IMAGES.lite6;
      if (p.includes('xarm 7') || p.includes('850')) return PRODUCT_IMAGES.xarm7;
      if (p.includes('uarm')) return PRODUCT_IMAGES.uarm;
      return PRODUCT_IMAGES.xarm6;
    }

    const STAGES = [
      { id: 1, label: 'Order Confirmed', sub: 'Shenzhen HQ' },
      { id: 2, label: 'Shenzhen Production', sub: 'Assembly & QA' },
      { id: 3, label: 'Intl. Transit to U.S.', sub: 'China → New York' },
      { id: 4, label: 'Arrived at UFACTORY U.S.', sub: '262 W 38th St #607, NY' },
      { id: 5, label: 'Shipped to Customer', sub: 'Dispatched from NYC' },
      { id: 6, label: 'Delivered to Customer', sub: 'Final Delivery' },
    ];

    // BUILT-IN REAL ORDERS FROM YOUR GOOGLE SHEET
    const SHEET_SEED_ROWS = [
      ['S2026110006A', 'LI100611266F1C', 'DL10001126001C', '192.168.1.173', 'UF1900261019B', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260056 & Vacuum LS100109260027'],
      ['S2026110006B', 'LI100611266F1D', 'DL10001126001D', '192.168.1.150', 'UF1900261019C', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260028 & Vacuum LS10010926002B'],
      ['S2026110006C', 'LI100611266F27', 'DL100011260025', '192.168.1.153', 'UF1900261019D', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126002E & Vacuum LS100109260028'],
      ['S2026110006D', 'LI100611266F10', 'DL100011260010', '192.168.1.166', 'UF1900261019E', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260027 & Vacuum LS10010926002D'],
      ['S2026110006E', 'LI100611266F03', 'DL100011260003', '192.168.1.156', 'UF1900261019F', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260053 & Vacuum LS10010926002C'],
      ['S2026110006F', 'LI100611266F0F', 'DL10001126000F', '192.168.1.164', 'UF190026101A0', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126004A & Vacuum LS100109260079'],
      ['S2026110006G', 'LI100611266F16', 'DL100011260016', '192.168.1.150', 'UF190026101A1', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126004C & Vacuum LS10010926007C'],
      ['S2026110006H', 'LI100611266F14', 'DL100011260014', '192.168.1.179', 'UF190026101A2', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126004F & Vacuum LS10010926007B'],
      ['S2026110006J', 'LI100611266F22', 'DL100011260022', '192.168.1.169', 'UF190026101A3', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260054 & Vacuum LS100109260023'],
      ['S2026110006K', 'LI100611266F1A', 'DL100011260019', '192.168.1.176', 'UF190026101A4', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-13', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260052 & Vacuum LS10010926007E'],
      ['S2026110007A', 'XI130510P67A69', 'AC130410A6006F', '192.168.1.195', 'UF190026101A5', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-19', 'xArm 6 (AC)', '', ''],
      ['S2026110007B', 'XI130511P66E02', 'AC130410A60073', '192.168.1.205', 'UF190026101A6', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-19', 'xArm 6 (AC)', '', ''],
      ['S2026110007C', 'XI130511P66E04', 'AC130410A60071', '192.168.1.202', 'UF190026101A7', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-19', 'xArm 6 (AC)', '', ''],
      ['S2026110007D', 'XI130510P66E18', 'AC130410A6006C', '192.168.1.215', 'UF190026101A8', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-19', 'xArm 6 (AC)', '', ''],
      ['S2026110007E', 'XI130511P67A01', 'AC130410A60061', '192.168.1.235', 'UF190026101A9', '11/30/2026', '385614423274', 'FedEx', 'On the way', '2026-11-19', 'xArm 6 (AC)', '', ''],
      ['S2026110003A', 'XF130511P67A09', 'AC130410A6006B', '192.168.1.205', 'UF1900261018E', '11/27/2026', '385540178483', 'FedEx', 'On the way', '2026-10-6', 'xArm 5 (AC)', '', ''],
      ['S2026110003B', 'XF130511P67A04', 'AC130410A60062', '192.168.1.232', 'UF1900261018F', '11/27/2026', '385540178483', 'FedEx', 'On the way', '2026-10-6', 'xArm 5 (AC)', '', ''],
      ['S2026110003C', 'XF130511P66E02', 'AC130410A6005B', '192.168.1.198', 'UF19002610190', '11/27/2026', '385540178483', 'FedEx', 'On the way', '2026-10-6', 'xArm 5 (AC)', '', ''],
      ['S2026110003D', 'XF130511P66E01', 'AC130410A6005A', '192.168.1.211', 'UF19002610191', '11/27/2026', '385540178483', 'FedEx', 'On the way', '2026-10-6', 'xArm 5 (AC)', '', ''],
      ['S2026110003E', 'XF130511P66A01', 'AC130410A60059', '192.168.1.234', 'UF19002610192', '11/27/2026', '385540178483', 'FedEx', 'On the way', '2026-10-6', 'xArm 5 (AC)', '', ''],
      ['S2026100027A', 'LI100610266F0B', 'DL10001026000B', '192.168.1.150', 'UF19002610183', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260015 & Vacuum LS100109260020'],
      ['S2026100027B', 'LI100611266F05', 'DL100011260005', '192.168.1.161', 'UF19002610184', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260014 & Vacuum LS10010926002E'],
      ['S2026100027C', 'LI100611266F04', 'DL100011260004', '192.168.1.157', 'UF19002610185', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126003E & Vacuum LS100109260022'],
      ['S2026100027D', 'LI100611266F0C', 'DL10001126000C', '192.168.1.161', 'UF19002610186', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260016 & Vacuum LS100109260021'],
      ['S2026100027E', 'LI100611266F11', 'DL100011260011', '192.168.1.181', 'UF19002610187', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260013 & Vacuum LS10010926001D'],
      ['S2026100027F', 'LI100611266F13', 'DL100011260013', '192.168.1.180', 'UF19002610188', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG100011260011 & Vacuum LS100109260026'],
      ['S2026100027G', 'LI100611266F17', 'DL100011260017', '192.168.1.167', 'UF19002610189', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126001F & Vacuum LS100109260029'],
      ['S2026100027H', 'LI100611266F1F', 'DL10001126001F', '192.168.1.184', 'UF1900261018A', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126001A & Vacuum LS100109260025'],
      ['S2026100027J', 'LI100611266F12', 'DL100011260012', '192.168.1.165', 'UF1900261018B', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126001D & Vacuum LS100109260024'],
      ['S2026100027K', 'LI100610266F17', 'DL100010260017', '192.168.1.185', 'UF1900261018C', '11/25/2026', '385384467433', 'FedEx', 'On the way', '2026-10-23', 'UFACTORY Lite 6 Kit', '', 'Includes Gripper LG10001126001C & Vacuum LS10010926002A'],
      ['S2026100022C', 'AG120109260061', '', '', 'UF19002610098', '10/28/2026', '879328131064', 'FedEx', 'On the way', '2026-10-16', 'xArm Gripper', '', ''],
      ['S2026070005A', 'XF130507P66A04', 'AC130407A60005', '192.168.1.229', 'UF190026070B9', '7/27/2026', '1846021763', 'DHL', 'On the way', '2026-7-6', 'xArm 5 (AC)', '', ''],
      ['S2026070005B', 'XF130506P66A02', 'AC130405A6004C', '192.168.1.203', 'UF190026070BA', '7/27/2026', '1846021763', 'DHL', 'On the way', '2026-7-6', 'xArm 5 (AC)', '', ''],
      ['S2025070001A', 'LI100606255F11', 'DL100006250055', '192.168.1.182', 'UF190025070028', '8/1/2025', '6111076664', 'UPS', 'On the way', '2025-7-27', 'UFACTORY Lite 6 Kit', '', ''],
      ['S2025070001L', 'LI100606255F17', 'DL100007250002', '192.168.1.154', 'UF190025070034', '8/1/2025', '6111076664', 'UPS', 'On the way', '2025-7-27', 'UFACTORY Lite 6 Kit', '', ''],
      ['S2026100025', 'PENDING-SN-025', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-10-19', 'UFACTORY 850 (AC) [Batch x5]', '', 'CUS032 — Queued for Shenzhen dispatch to NYC U.S. Hub'],
      ['S2026100018', 'PENDING-SN-018', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-10-9', 'UFACTORY 850 (AC) [Batch x5]', '', 'Queued at Shenzhen Factory for U.S. Hub dispatch'],
      ['S2026100019', 'PENDING-SN-019', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-10-9', 'UFACTORY 850 (AC) [Batch x5]', '', 'Queued at Shenzhen Factory for U.S. Hub dispatch'],
      ['S2026100008', 'PENDING-SN-008', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-10-6', 'UFACTORY 850 (AC) [Batch x5]', '', 'Queued at Shenzhen Factory for U.S. Hub dispatch'],
      ['S2026110004', 'PENDING-SN-104', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-11-4', 'xArm 5 (AC) [Batch x5]', '', 'Queued at Shenzhen Factory for U.S. Hub dispatch'],
      ['S2026110008', 'PENDING-SN-108', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-11-19', 'xArm 6 (AC) [Batch x5]', '', 'Queued at Shenzhen Factory for U.S. Hub dispatch'],
      ['S2026110001', 'PENDING-SN-101', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-11-4', 'xArm Gripper [Batch x10]', '', 'Queued at Shenzhen Factory for U.S. Hub dispatch'],
      ['UF-20261201', 'PENDING-SN-1201', '', '', '', '', '', 'TBD', 'Pending Shipping', '2026-12-1', 'UFACTORY Lite 6 Kit [Batch x10]', '', 'Ordered Dec 1, 2026 — Awaiting factory dispatch to NYC U.S. Hub'],
      ['S2025100005H', 'XI130510J56A2A', 'AC130409A5003E', '192.168.1.200', 'UF190025100011', '10/29/2025', '394711910585', 'FedEx', 'Missing', '2025-10-6', 'xArm 6 (AC)', '', 'FedEx lost this before it made it to UFUS (262 W 38th St #607, NY)'],
      ['S2024100030', 'AG101103240106', '', '', 'UF190024100062', '11/7/2024', '281516566076', 'FedEx', 'Missing', '10/28/2024', 'xArm Gripper', '2024-11-12', 'Went missing from U.S. facility inventory'],
      ['S2026100007A', 'FX851011Q64E05', 'DC850006B6002D', '192.168.1.235', 'UF1900261015A', '11/19/2026', '385047294965', 'FedEx', 'In Stock', '2026-10-6', 'UFACTORY 850 (DC)', '11/25/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026100007B', 'FX851011Q64B01', 'AC850008A60050', '192.168.1.224', 'UF1900261015B', '11/19/2026', '385047294965', 'FedEx', 'In Stock', '2026-10-6', 'UFACTORY 850 (AC)', '11/25/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026100007C', 'FX851011Q64E03', 'AC850008A6004F', '192.168.1.226', 'UF1900261015C', '11/19/2026', '385047294965', 'FedEx', 'In Stock', '2026-10-6', 'UFACTORY 850 (AC)', '11/25/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026100007D', 'FX851010Q64B1B', 'AC850008A6004B', '192.168.1.230', 'UF1900261015D', '11/19/2026', '385047294965', 'FedEx', 'In Stock', '2026-10-6', 'UFACTORY 850 (AC)', '11/25/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026100007E', 'FX851011Q64X0D', 'AC850008A60042', '192.168.1.208', 'UF1900261015E', '11/19/2026', '385047294965', 'FedEx', 'In Stock', '2026-10-6', 'UFACTORY 850 (AC)', '11/24/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026090001A', 'XF130510P67A03', 'AC130410A6004D', '192.168.1.218', 'UF19002610155', '11/19/2026', '385047227784', 'FedEx', 'In Stock', '2026-8-26', 'xArm 5 (AC)', '11/24/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026100010A', 'XI130510P67A60', 'AC130410A60023', '192.168.1.238', 'UF19002610104', '11/11/2026', '384656694386', 'FedEx', 'In Stock', '2026-10-6', 'xArm 6 (AC)', '11/17/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026090023E', 'XS130509P66E21', 'AC130409A60069', '192.168.1.207', 'UF19002609129', '10/9/2026', '878423893088', 'FedEx', 'In Stock', '2026-9-9', 'xArm 7 (AC)', '10/16/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026100015', 'AL151109260007', 'MC13050926000D', '192.168.1.201', 'UF19002610072', '10/23/2026', '879261145940', 'FedEx', 'In Stock', '2026-10-5', 'xArm Linear Motor (1500mm)', '11/2/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
      ['S2026100016', 'AL07110926000B', 'MC13050926000E', '192.168.1.206', 'UF19002610089', '10/28/2026', '879328131064', 'FedEx', 'In Stock', '2026-10-5', 'xArm Linear Motor (700mm)', '11/2/2026', 'Received at UFACTORY U.S. Facility (NYC) — ready for customer shipment'],
    ];

    function computeStageAndEta(statusNorm, shipDate, recvDate) {
      if (/pending/i.test(statusNorm)) {
        return { stage: 2, eta: 'Awaiting Shenzhen Dispatch to UFACTORY U.S. (NYC)' };
      }
      if (/on the way/i.test(statusNorm)) {
        return {
          stage: 3,
          eta: shipDate && shipDate !== '—'
            ? `En Route to UFACTORY U.S. (NYC) • Shipped ${shipDate}`
            : 'In Transit from Shenzhen HQ to UFACTORY U.S. (NYC)',
        };
      }
      if (/shipped to customer/i.test(statusNorm)) {
        return { stage: 5, eta: 'Dispatched from UFACTORY U.S. (NYC) to Customer' };
      }
      if (/delivered/i.test(statusNorm)) {
        return { stage: 6, eta: recvDate && recvDate !== '—' ? `Delivered to Customer (${recvDate})` : 'Delivered to Customer' };
      }
      if (/missing|rma/i.test(statusNorm)) {
        return { stage: 3, eta: 'Under Carrier Investigation (Before U.S. Hub Intake)' };
      }
      return {
        stage: 4,
        eta: recvDate && recvDate !== '—'
          ? `Arrived at UFACTORY U.S. (NYC) ${recvDate} — Ready for Customer Dispatch`
          : 'At UFACTORY U.S. (NYC) — Ready for Customer Dispatch',
      };
    }

    function buildOrderFromRow(row, idx) {
      const [ufOrder, serial, controlBox, ip, carton, shipDate, awb, courier, rawStatus, orderDate, product, recvDate, notes] = row;
      const cleanId = (ufOrder || `ROW-${idx + 1}`).replace(/\s+/g, ' ').trim();
      const primarySerial = (serial || '').split(/\r?\n/)[0].trim() || cleanId;
      const statusNorm = (rawStatus || 'In Stock').trim();

      const { stage, eta } = computeStageAndEta(statusNorm, shipDate, recvDate);
      const delayReason = /missing|rma/i.test(statusNorm)
        ? (notes || 'Flagged as Missing/RMA in UFACTORY sheet. Operations notified.')
        : '';

      const updates = [];
      if (recvDate) {
        updates.push({
          time: recvDate,
          note: `Arrived & checked in at ${US_FACILITY.name} (${US_FACILITY.address}) — ready for final shipment to customer (${statusNorm}).`,
        });
      }
      if (shipDate) {
        updates.push({
          time: shipDate,
          note: `Dispatched from Shenzhen HQ to ${US_FACILITY.name} (${US_FACILITY.address}) via ${courier || 'Express'} (AWB: ${awb || 'N/A'} | Serial #: ${primarySerial} | Carton: ${carton || 'N/A'}).`,
        });
      }
      if (orderDate) {
        updates.push({
          time: orderDate,
          note: `Order ${cleanId} confirmed at Shenzhen HQ for ${product || 'UFACTORY Hardware'}.`,
        });
      }
      if (notes) updates.unshift({ time: 'Sheet Note', note: notes });
      if (!updates.length) updates.push({ time: 'Synced', note: `Status: ${statusNorm}` });

      return {
        id: cleanId,
        product: product || 'UFACTORY Hardware',
        email: 'support@ufactory.cc',
        origin: 'Shenzhen HQ, China',
        usHub: `${US_FACILITY.name} (${US_FACILITY.address})`,
        destination: 'Customer Delivery Address',
        carrier: courier || 'TBD',
        awb: awb || '—',
        trackingNumber: primarySerial,
        controlBoxSN: controlBox || '—',
        ipAddress: ip || '—',
        cartonBox: carton || '—',
        orderDate: orderDate || '—',
        shipDate: shipDate || '—',
        recvDate: recvDate || '—',
        stage,
        status: statusNorm,
        eta,
        delayReason,
        notes: notes || '',
        updates,
        _usHubMigrated: true,
      };
    }

    let orders = {};
    function loadOrders() {
      const saved = localStorage.getItem('ufactory_sheet_orders_v1');
      if (saved) {
        try {
          const parsed = JSON.parse(saved);
          if (parsed && Object.keys(parsed).length > 0) {
            let migratedAny = false;
            Object.values(parsed).forEach((o) => {
              if (!o._usHubMigrated) {
                const mapped = computeStageAndEta(o.status, o.shipDate, o.recvDate);
                o.stage = mapped.stage;
                o.eta = mapped.eta;
                o.origin = 'Shenzhen HQ, China';
                o.usHub = `${US_FACILITY.name} (${US_FACILITY.address})`;
                if (!o.destination || o.destination === 'UFACTORY U.S. Hub') {
                  o.destination = 'Customer Delivery Address';
                }
                o._usHubMigrated = true;
                migratedAny = true;
              }
            });
            orders = parsed;
            if (migratedAny) persistOrders();
            return;
          }
        } catch (e) {}
      }
      orders = {};
      SHEET_SEED_ROWS.forEach((r, i) => {
        const obj = buildOrderFromRow(r, i);
        let key = obj.id;
        let counter = 2;
        while (orders[key]) { key = `${obj.id}-${counter++}`; }
        obj.id = key;
        orders[key] = obj;
      });
    }

    function persistOrders() {
      try { localStorage.setItem('ufactory_sheet_orders_v1', JSON.stringify(orders)); } catch (e) {}
    }

    let adminAlerts = [
      {
        id: 'ALT-101',
        orderId: 'S2026110006A',
        customer: 'support@ufactory.cc',
        type: 'In-Transit to NYC Hub',
        status: 'On the way',
        message: 'Batch S2026110006A–K (10x Lite 6 Kits, FedEx 385614423274) departed Shenzhen 11/30/2026 en route to UFACTORY U.S. (262 W 38th St #607, NY).',
        timestamp: 'Nov 30, 2026',
        resolved: false,
      },
      {
        id: 'ALT-102',
        orderId: 'S2025100005H',
        customer: 'support@ufactory.cc',
        type: 'Missing Shipment',
        status: 'Missing',
        message: 'Serial # XI130510J56A2A (xArm 6 AC) marked Missing — FedEx lost unit before arriving at UFACTORY U.S. (262 W 38th St #607, NY).',
        timestamp: 'Sheet Flag',
        resolved: false,
      },
    ];

    const faqs = [
      {
        id: 1,
        category: 'U.S. Facility (NYC)',
        question: 'Does UFACTORY China ship directly to me, or through a U.S. facility first?',
        answer: 'UFACTORY headquarters in Shenzhen, China does NOT ship directly to U.S. customers. Every order ships first from Shenzhen HQ to the UFACTORY U.S. Facility at 262 W 38th Street #607, New York, NY 10018. Once received and checked in at our New York facility (Stage 4), it is dispatched domestically to your final delivery address (Stages 5–6).',
      },
      {
        id: 2,
        category: 'Tracking by Serial #',
        question: 'How do I know when my order has reached the UFACTORY U.S. facility?',
        answer: 'Search using your UF Order # (e.g., S2026110006A), Robot Serial #, Courier AWB, Control Box SN, or Carton #. Check the U.S. Facility Handoff card and Stage 4 ("Arrived at UFACTORY U.S. — 262 W 38th St #607, NY") — orders marked "In Stock" or Stage 4+ have arrived in New York.',
      },
      {
        id: 3,
        category: 'Shenzhen Production',
        question: 'What does "Pending Shipping" mean?',
        answer: 'Orders marked Pending Shipping are confirmed and queued at UFACTORY’s Shenzhen factory for final assembly, calibration QA, and courier handoff to our New York U.S. facility (typically 3–5 business days processing).',
      },
      {
        id: 4,
        category: 'Customs & Carriers',
        question: 'Which couriers deliver UFACTORY orders?',
        answer: 'International shipments from Shenzhen HQ to UFACTORY U.S. (262 W 38th Street #607, New York, NY 10018) dispatch via FedEx, DHL Express, or UPS. After U.S. intake and inspection in New York, your order is forwarded to your delivery address.',
      },
      {
        id: 5,
        category: 'Support & Warranty',
        question: 'Who do I contact for missing or damaged shipments?',
        answer: 'Report lost or transit-damaged shipments within 2 days of delivery with photos to support@ufactory.cc (sales inquiries: sales@ufactory.cc), or escalate directly to a Human Agent in chat.',
      },
    ];

    let currentView = 'customer';
    let selectedOrderId = 'S2026110006A';
    let activeStatusFilter = 'All';
    let chatMode = 'ai';
    let selectedFaqCategory = 'All';
    let isAdminAuthenticated = false;
    const openFaqIds = new Set([1]);
    const chatHistories = {};

    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function showToast(message) {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const toast = document.createElement('div');
      toast.className = 'bg-slate-900 text-white px-4 py-2.5 rounded-lg text-xs font-mono font-semibold shadow-lg border-l-4 border-orange-500';
      toast.textContent = message;
      container.appendChild(toast);
      setTimeout(() => toast.remove(), 3200);
    }

    // ==================== CSV / TSV SHEET PARSER ====================
    function parseDelimitedText(text) {
      const firstLine = text.split(/\r?\n/)[0] || '';
      const delim = (firstLine.split('\t').length > firstLine.split(',').length) ? '\t' : ',';
      const rows = [];
      let cur = '', inQuotes = false, row = [];
      for (let i = 0; i < text.length; i++) {
        const ch = text[i], next = text[i + 1];
        if (ch === '"') {
          if (inQuotes && next === '"') { cur += '"'; i++; }
          else inQuotes = !inQuotes;
        } else if (ch === delim && !inQuotes) {
          row.push(cur.trim()); cur = '';
        } else if ((ch === '\n' || ch === '\r') && !inQuotes) {
          if (ch === '\r' && next === '\n') i++;
          row.push(cur.trim()); cur = '';
          if (row.some(cell => cell !== '')) rows.push(row);
          row = [];
        } else {
          cur += ch;
        }
      }
      if (cur.length || row.length) {
        row.push(cur.trim());
        if (row.some(cell => cell !== '')) rows.push(row);
      }
      return rows;
    }

    function handleSheetFileUpload(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        const rows = parseDelimitedText(String(e.target.result || ''));
        if (rows.length < 2) return showToast('Could not find order rows in file');

        const headers = rows[0].map(h => h.toLowerCase());
        const findCol = (keywords) => headers.findIndex(h => keywords.some(k => h.includes(k)));
        const idxOrder = findCol(['uf order', 'order number']);
        const idxSerial = findCol(['serial']);
        const idxCtrl = findCol(['control box']);
        const idxIp = findCol(['ip address']);
        const idxCarton = findCol(['carton']);
        const idxShip = findCol(['shipping date']);
        const idxAwb = findCol(['tracking number']);
        const idxCourier = findCol(['courier']);
        const idxUfNotes = findCol(['uf notes']);
        const idxStatus = findCol(['status']);
        const idxOrderDate = findCol(['order date']);
        const idxProd = findCol(['product']);
        const idxRecv = findCol(['receiving date']);
        const idxNotes = headers.lastIndexOf('notes');

        const imported = {};
        let count = 0;
        for (let i = 1; i < rows.length; i++) {
          const r = rows[i];
          const prod = idxProd >= 0 ? r[idxProd] : '';
          const ord = idxOrder >= 0 ? r[idxOrder] : '';
          const ser = idxSerial >= 0 ? r[idxSerial] : '';
          const st = idxStatus >= 0 ? r[idxStatus] : '';
          if (!ord && !ser && !prod) continue;

          const noteCombined = [idxUfNotes >= 0 ? r[idxUfNotes] : '', idxNotes >= 0 ? r[idxNotes] : ''].filter(Boolean).join(' • ');
          const obj = buildOrderFromRow([
            ord || `UF-${i}`,
            ser,
            idxCtrl >= 0 ? r[idxCtrl] : '',
            idxIp >= 0 ? r[idxIp] : '',
            idxCarton >= 0 ? r[idxCarton] : '',
            idxShip >= 0 ? r[idxShip] : '',
            idxAwb >= 0 ? r[idxAwb] : '',
            idxCourier >= 0 ? r[idxCourier] : '',
            st || 'In Stock',
            idxOrderDate >= 0 ? r[idxOrderDate] : '',
            prod,
            idxRecv >= 0 ? r[idxRecv] : '',
            noteCombined,
          ], i);

          let key = obj.id;
          let dup = 2;
          while (imported[key]) { key = `${obj.id}-${dup++}`; }
          obj.id = key;
          imported[key] = obj;
          count++;
        }

        if (count > 0) {
          orders = imported;
          persistOrders();
          selectedOrderId = Object.keys(orders)[0];
          updateHeaderCount();
          renderStatusFilters();
          renderOrderDirectory();
          renderTracker();
          renderChat();
          renderAdmin();
          showToast(`Imported ${count} shipping orders from ${file.name}`);
        } else {
          showToast('No valid order rows found');
        }
      };
      reader.readAsText(file);
      event.target.value = '';
    }

    function resetToDefaultSheet() {
      localStorage.removeItem('ufactory_sheet_orders_v1');
      loadOrders();
      selectedOrderId = Object.keys(orders)[0];
      updateHeaderCount();
      renderStatusFilters();
      renderOrderDirectory();
      renderTracker();
      renderChat();
      renderAdmin();
      showToast('Restored built-in UFACTORY sheet orders');
    }

    // ==================== ADMIN AUTH ====================
    function syncAdminAccessUI() {
      const loginGate = document.getElementById('admin-login-gate');
      const dashboard = document.getElementById('admin-dashboard-content');
      const lockIcon = document.getElementById('nav-admin-lock-icon');
      const navBadge = document.getElementById('nav-alert-badge');
      const sessionEmail = document.getElementById('admin-session-email');

      if (isAdminAuthenticated) {
        loginGate?.classList.add('hidden');
        dashboard?.classList.remove('hidden');
        lockIcon?.classList.add('hidden');
        navBadge?.classList.remove('hidden');
        if (sessionEmail) sessionEmail.textContent = ADMIN_CREDENTIALS.email;
        updateAdminBadge();
        renderAdmin();
      } else {
        loginGate?.classList.remove('hidden');
        dashboard?.classList.add('hidden');
        lockIcon?.classList.remove('hidden');
        navBadge?.classList.add('hidden');
      }
    }

    function handleAdminLogin(event) {
      event.preventDefault();
      const emailInput = document.getElementById('admin-login-email');
      const pwInput = document.getElementById('admin-login-password');
      const errEl = document.getElementById('admin-login-error');

      if (
        (emailInput?.value || '').trim().toLowerCase() === ADMIN_CREDENTIALS.email.toLowerCase() &&
        (pwInput?.value || '') === ADMIN_CREDENTIALS.password
      ) {
        isAdminAuthenticated = true;
        errEl?.classList.add('hidden');
        document.getElementById('admin-login-form')?.reset();
        syncAdminAccessUI();
        showToast(`Signed in as ${ADMIN_CREDENTIALS.email}`);
      } else {
        if (errEl) {
          errEl.textContent = 'Access denied. Invalid admin email or password.';
          errEl.classList.remove('hidden');
        }
        if (pwInput) pwInput.value = '';
      }
    }

    function handleAdminLogout() {
      isAdminAuthenticated = false;
      syncAdminAccessUI();
      showToast('Admin panel locked');
    }

    function toggleAdminPasswordVisibility() {
      const pwInput = document.getElementById('admin-login-password');
      const btn = document.getElementById('toggle-pw-btn');
      if (!pwInput || !btn) return;
      const isHidden = pwInput.type === 'password';
      pwInput.type = isHidden ? 'text' : 'password';
      btn.textContent = isHidden ? 'Hide' : 'Show';
    }

    // ==================== CORE UI & TRACKING ====================
    function updateHeaderCount() {
      const el = document.getElementById('header-order-count');
      if (el) el.textContent = `${Object.keys(orders).length} Sheet Orders`;
    }

    function getStatusBadgeClasses(status) {
      const s = (status || '').toLowerCase();
      if (s.includes('delay') || s.includes('missing') || s.includes('rma')) return 'uf-orange text-white border-orange-400';
      if (s.includes('on the way')) return 'bg-sky-500/20 text-sky-300 border-sky-400/50';
      if (s.includes('pending')) return 'bg-amber-500/20 text-amber-300 border-amber-400/50';
      if (s.includes('shipped to customer')) return 'bg-indigo-500/20 text-indigo-300 border-indigo-400/50';
      return 'bg-emerald-500/20 text-emerald-300 border-emerald-400/50';
    }

    function getTableStatusPill(status) {
      const s = (status || '').toLowerCase();
      if (s.includes('delay') || s.includes('missing') || s.includes('rma')) return 'bg-red-100 text-red-800 border-red-200';
      if (s.includes('on the way')) return 'bg-sky-100 text-sky-800 border-sky-200';
      if (s.includes('pending')) return 'bg-amber-100 text-amber-800 border-amber-200';
      if (s.includes('shipped to customer')) return 'bg-indigo-100 text-indigo-800 border-indigo-200';
      return 'bg-emerald-100 text-emerald-800 border-emerald-200';
    }

    function getUsHubStatusInfo(order) {
      const s = (order.status || '').toLowerCase();
      if (s.includes('missing') || s.includes('rma')) {
        return {
          received: false,
          receivedText: 'Received at U.S. Facility: NO',
          receivedClass: 'bg-red-100 text-red-800 border-red-300',
          pillText: 'Exception Before NYC Hub',
          pillClass: 'bg-red-50 text-red-700 border-red-200',
          desc: `Carrier/inventory exception before normal check-in at ${US_FACILITY.name} (${US_FACILITY.address}). Operations has been alerted.`,
          stepIndex: 1,
        };
      }
      if (order.stage <= 2 || s.includes('pending')) {
        return {
          received: false,
          receivedText: 'Received at U.S. Facility: NO',
          receivedClass: 'bg-amber-100 text-amber-900 border-amber-300',
          pillText: 'Still at Shenzhen HQ',
          pillClass: 'bg-amber-50 text-amber-800 border-amber-200',
          desc: `Currently at Shenzhen HQ in China. It will ship first to ${US_FACILITY.name} (${US_FACILITY.address}) before forwarding to you.`,
          stepIndex: 0,
        };
      }
      if (order.stage === 3) {
        return {
          received: false,
          receivedText: 'Received at U.S. Facility: NO (In Transit)',
          receivedClass: 'bg-sky-100 text-sky-900 border-sky-300',
          pillText: 'In Transit: China → NYC',
          pillClass: 'bg-sky-50 text-sky-800 border-sky-200',
          desc: `Departed Shenzhen HQ and currently in international transit to ${US_FACILITY.name} (${US_FACILITY.address}). Not yet received in New York.`,
          stepIndex: 1,
        };
      }
      if (order.stage === 4) {
        return {
          received: true,
          receivedText: 'Received at U.S. Facility: YES',
          receivedClass: 'bg-emerald-100 text-emerald-900 border-emerald-300',
          pillText: 'At UFACTORY U.S. (NYC)',
          pillClass: 'bg-emerald-50 text-emerald-800 border-emerald-200',
          desc: `Arrived and checked in at ${US_FACILITY.name} (${US_FACILITY.address})${order.recvDate && order.recvDate !== '—' ? ` on ${order.recvDate}` : ''}. Ready for domestic dispatch to you.`,
          stepIndex: 2,
        };
      }
      if (order.stage === 5) {
        return {
          received: true,
          receivedText: 'Received at U.S. Facility: YES (Forwarded)',
          receivedClass: 'bg-indigo-100 text-indigo-900 border-indigo-300',
          pillText: 'In Transit: NYC → Customer',
          pillClass: 'bg-indigo-50 text-indigo-800 border-indigo-200',
          desc: `Cleared ${US_FACILITY.name} (${US_FACILITY.address}) and currently in transit to ${order.destination}.`,
          stepIndex: 3,
        };
      }
      return {
        received: true,
        receivedText: 'Received at U.S. Facility: YES (Completed)',
        receivedClass: 'bg-emerald-100 text-emerald-900 border-emerald-300',
        pillText: 'Delivered to Customer',
        pillClass: 'bg-emerald-50 text-emerald-800 border-emerald-200',
        desc: `Processed through ${US_FACILITY.name} (${US_FACILITY.address}) and delivered to ${order.destination}.`,
        stepIndex: 4,
      };
    }

    function updateClocks() {
      const now = new Date();
      const szEl = document.getElementById('clock-sz');
      const usEl = document.getElementById('clock-us');
      if (szEl) szEl.textContent = now.toLocaleTimeString('en-US', { timeZone: 'Asia/Shanghai', hour: '2-digit', minute: '2-digit', hour12: false });
      if (usEl) usEl.textContent = now.toLocaleTimeString('en-US', { timeZone: 'America/New_York', hour: '2-digit', minute: '2-digit', hour12: true });
    }

    function switchView(viewName) {
      currentView = viewName;
      const views = { customer: document.getElementById('view-customer'), admin: document.getElementById('view-admin'), faq: document.getElementById('view-faq') };
      const tabs = { customer: document.getElementById('tab-customer'), admin: document.getElementById('tab-admin'), faq: document.getElementById('tab-faq') };

      Object.keys(views).forEach((key) => {
        const isActive = key === viewName;
        if (views[key]) views[key].classList.toggle('hidden', !isActive);
        if (tabs[key]) {
          tabs[key].className = isActive
            ? 'nav-tab uf-orange flex items-center gap-2 px-3.5 py-2 text-xs sm:text-sm font-bold rounded-lg border border-orange-400 text-white transition-all cursor-pointer'
            : 'nav-tab bg-slate-900 hover:bg-slate-800 flex items-center gap-2 px-3.5 py-2 text-xs sm:text-sm font-medium rounded-lg border border-slate-700 text-slate-300 hover:text-white transition-all cursor-pointer';
        }
      });

      if (viewName === 'customer') {
        renderStatusFilters();
        renderOrderDirectory();
        renderTracker();
        renderChat();
      } else if (viewName === 'admin') {
        syncAdminAccessUI();
      } else if (viewName === 'faq') {
        renderFAQs();
      }
    }

    function renderStatusFilters() {
      const container = document.getElementById('status-filter-pills');
      if (!container) return;
      const all = Object.values(orders);
      const counts = {
        All: all.length,
        'On the way': all.filter(o => /on the way/i.test(o.status)).length,
        'Pending Shipping': all.filter(o => /pending/i.test(o.status)).length,
        'At UFACTORY U.S.': all.filter(o => /in stock/i.test(o.status)).length,
        'Shipped / Delivered': all.filter(o => /shipped to customer|delivered/i.test(o.status)).length,
        'Issue / Missing': all.filter(o => /missing|delay|rma/i.test(o.status)).length,
      };

      container.innerHTML = Object.entries(counts).map(([label, count]) => {
        const active = activeStatusFilter === label;
        return `
          <button type="button" onclick="setStatusFilter('${escapeHtml(label)}')"
            class="px-3 py-1 rounded-full text-xs font-mono font-bold border transition-all cursor-pointer ${
              active ? 'uf-orange text-white border-orange-500' : 'gloss-gray text-slate-700 border-slate-300 hover:text-slate-900'
            }">
            ${escapeHtml(label)} (${count})
          </button>
        `;
      }).join('');
    }

    function setStatusFilter(filter) {
      activeStatusFilter = filter;
      renderStatusFilters();
      renderOrderDirectory();
    }

    function getFilteredOrders() {
      const q = (document.getElementById('order-search-input')?.value || '').replace(/["'#]/g, '').trim().toLowerCase();
      return Object.values(orders).filter((o) => {
        if (activeStatusFilter === 'On the way' && !/on the way/i.test(o.status)) return false;
        if (activeStatusFilter === 'Pending Shipping' && !/pending/i.test(o.status)) return false;
        if (activeStatusFilter === 'At UFACTORY U.S.' && !/in stock/i.test(o.status)) return false;
        if (activeStatusFilter === 'Shipped / Delivered' && !/shipped to customer|delivered/i.test(o.status)) return false;
        if (activeStatusFilter === 'Issue / Missing' && !/missing|delay|rma/i.test(o.status)) return false;

        if (!q) return true;
        return (
          o.id.toLowerCase().includes(q) ||
          o.trackingNumber.toLowerCase().includes(q) ||
          o.awb.toLowerCase().includes(q) ||
          o.controlBoxSN.toLowerCase().includes(q) ||
          o.cartonBox.toLowerCase().includes(q) ||
          o.product.toLowerCase().includes(q) ||
          o.carrier.toLowerCase().includes(q)
        );
      });
    }

    function renderOrderDirectory() {
      const tbody = document.getElementById('order-directory-tbody');
      const countEl = document.getElementById('directory-count-label');
      if (!tbody) return;

      const list = getFilteredOrders();
      if (countEl) countEl.textContent = `Showing ${list.length} of ${Object.keys(orders).length} orders`;

      if (!list.length) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-5 text-center text-slate-500 font-mono">No matching shipping orders found.</td></tr>`;
        return;
      }

      tbody.innerHTML = list.slice(0, 150).map((o) => {
        const isSel = o.id === selectedOrderId;
        const displayStatus = /^in stock$/i.test(o.status) ? 'At U.S. Hub (NYC)' : o.status;
        return `
          <tr onclick="selectOrder('${escapeHtml(o.id)}')" class="cursor-pointer transition-colors ${isSel ? 'bg-orange-50/90 font-semibold' : 'bg-white hover:bg-slate-50'}">
            <td class="py-2 px-3 font-mono font-bold ${isSel ? 'text-orange-700' : 'text-slate-900'}">${escapeHtml(o.id)}</td>
            <td class="py-2 px-3 font-mono text-slate-700">${escapeHtml(o.trackingNumber)}</td>
            <td class="py-2 px-3 text-slate-800">${escapeHtml(o.product)}</td>
            <td class="py-2 px-3 font-mono text-slate-600">${escapeHtml(o.carrier)} ${o.awb !== '—' ? '• ' + escapeHtml(o.awb) : ''}</td>
            <td class="py-2 px-3 font-mono text-slate-500">${escapeHtml(o.recvDate !== '—' ? o.recvDate : o.shipDate)}</td>
            <td class="py-2 px-3 text-right">
              <span class="inline-block px-2 py-0.5 rounded-full text-[10px] font-mono font-bold border ${getTableStatusPill(o.status)}">${escapeHtml(displayStatus)}</span>
            </td>
          </tr>
        `;
      }).join('');
    }

    function selectOrder(orderId) {
      if (!orders[orderId]) return;
      selectedOrderId = orderId;
      ensureOrderChatHistory(orderId);
      document.getElementById('search-error')?.classList.add('hidden');
      renderOrderDirectory();
      renderTracker();
      renderChat();
    }

    function handleOrderSearch(event) {
      event.preventDefault();
      const errEl = document.getElementById('search-error');
      const matches = getFilteredOrders();
      if (matches.length > 0) {
        selectOrder(matches[0].id);
        showToast(`Tracking #${matches[0].id} • SN: ${matches[0].trackingNumber}`);
        const card = document.getElementById('tracker-main-card');
        if (card) {
          card.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
          card.classList.add('ring-4', 'ring-orange-500/70');
          setTimeout(() => card.classList.remove('ring-4', 'ring-orange-500/70'), 900);
        }
        return;
      }
      if (errEl) {
        errEl.textContent = 'No shipping order matched your search. Clear filters or try another Serial # / UF Order #.';
        errEl.classList.remove('hidden');
      }
    }

    function renderTracker() {
      const order = orders[selectedOrderId];
      if (!order) return;

      document.getElementById('tracker-email').textContent = order.email;
      document.getElementById('tracker-order-id').textContent = `#${order.id}`;
      document.getElementById('tracker-product-name').textContent = order.product;
      document.getElementById('tracker-route').textContent =
        `${order.origin} → UFACTORY U.S. (${US_FACILITY.short}) → ${order.destination} | Ordered: ${order.orderDate}`;
      document.getElementById('tracker-eta').textContent = order.eta;
      document.getElementById('tracker-serial-highlight').textContent = order.trackingNumber;
      document.getElementById('tracker-stage-counter').textContent = `Stage ${order.stage} of ${STAGES.length}`;

      document.getElementById('meta-courier-awb').textContent = `${order.carrier}${order.awb !== '—' ? ' • ' + order.awb : ''}`;
      document.getElementById('meta-control-box').textContent = order.controlBoxSN;
      document.getElementById('meta-ip').textContent = order.ipAddress;
      document.getElementById('meta-carton').textContent = order.cartonBox;

      const imgEl = document.getElementById('tracker-product-img');
      const fallbackEl = document.getElementById('tracker-img-fallback');
      const fallbackName = document.getElementById('tracker-img-fallback-name');
      if (imgEl && fallbackEl) {
        imgEl.style.display = 'block';
        fallbackEl.classList.add('hidden');
        fallbackName.textContent = order.product;
        imgEl.src = getProductImage(order.product);
        imgEl.alt = order.product;
      }

      const badge = document.getElementById('tracker-status-badge');
      badge.className = `inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold border ${getStatusBadgeClasses(order.status)}`;
      badge.textContent = /^in stock$/i.test(order.status) ? 'At UFACTORY U.S. (NYC)' : order.status;

      // Render U.S. Facility Handoff Card
      const hubInfo = getUsHubStatusInfo(order);
      const hubFlag = document.getElementById('us-hub-received-flag');
      const hubPill = document.getElementById('us-hub-status-pill');
      const hubDesc = document.getElementById('us-hub-status-desc');
      const hubCustDest = document.getElementById('hub-leg-cust-dest');

      if (hubFlag) {
        hubFlag.className = `inline-flex items-center px-2.5 py-1 rounded-full text-[11px] font-mono font-extrabold border ${hubInfo.receivedClass}`;
        hubFlag.textContent = hubInfo.receivedText;
      }
      if (hubPill) {
        hubPill.className = `inline-flex items-center px-2 py-0.5 rounded-full text-[10px] font-mono font-bold border ${hubInfo.pillClass}`;
        hubPill.textContent = hubInfo.pillText;
      }
      if (hubDesc) hubDesc.textContent = hubInfo.desc;
      if (hubCustDest) hubCustDest.textContent = order.destination || 'Customer';

      const flowEls = [
        document.getElementById('hub-leg-cn'),
        document.getElementById('hub-transit-1'),
        document.getElementById('hub-leg-us'),
        document.getElementById('hub-transit-2'),
        document.getElementById('hub-leg-cust'),
      ];

      flowEls.forEach((el, idx) => {
        if (!el) return;
        const isDone = idx < hubInfo.stepIndex;
        const isActive = idx === hubInfo.stepIndex;
        const isTransit = idx === 1 || idx === 3;
        const basePad = isTransit ? 'px-2 py-2 text-center' : 'px-2.5 py-2';

        if (isActive) {
          el.className = `rounded-lg border-2 border-orange-500 ${basePad} bg-orange-50 text-orange-900 shadow-xs`;
        } else if (isDone) {
          el.className = `rounded-lg border border-slate-800 ${basePad} bg-slate-900 text-white`;
        } else {
          el.className = `rounded-lg border border-slate-200 ${basePad} bg-white text-slate-400`;
        }

        const innerDivs = el.querySelectorAll('div');
        if (innerDivs[1]) {
          innerDivs[1].className = isActive
            ? 'font-semibold text-orange-950 mt-0.5 truncate'
            : isDone
            ? 'font-semibold text-white mt-0.5 truncate'
            : 'font-semibold text-slate-400 mt-0.5 truncate';
        }
      });

      const delayBox = document.getElementById('tracker-delay-box');
      if (/delay|missing|rma/i.test(order.status) || order.delayReason) {
        delayBox.classList.remove('hidden');
        document.getElementById('tracker-delay-reason').textContent =
          order.delayReason || 'Shipment flagged for customs or carrier review.';
        document.getElementById('tracker-delay-eta').textContent = order.eta;
      } else {
        delayBox.classList.add('hidden');
      }

      const stepper = document.getElementById('tracker-stepper');
      stepper.innerHTML = STAGES.map((st) => {
        const isDone = st.id < order.stage;
        const isCurrent = st.id === order.stage;
        const cardClass = isCurrent
          ? 'uf-orange text-white border border-orange-500'
          : isDone
          ? 'bg-slate-900 text-white border border-slate-800'
          : 'border border-slate-200 bg-slate-50 text-slate-400';
        const numClass = isCurrent
          ? 'bg-white text-orange-600'
          : isDone
          ? 'bg-orange-500 text-white'
          : 'bg-slate-200 text-slate-500';
        const subClass = isCurrent
          ? 'text-orange-100'
          : isDone
          ? 'text-slate-300'
          : 'text-slate-400';

        return `
          <div class="rounded-lg p-3 ${cardClass}">
            <div class="flex items-center justify-between gap-1 mb-1.5">
              <span class="w-5 h-5 rounded-full font-mono text-[11px] font-bold flex items-center justify-center ${numClass}">${st.id}</span>
              <span class="font-mono text-[10px] uppercase font-bold">${isCurrent ? 'Active' : isDone ? 'Done' : 'Pending'}</span>
            </div>
            <div class="text-xs font-bold leading-snug">${escapeHtml(st.label)}</div>
            <div class="text-[10px] font-mono mt-0.5 ${subClass}">${escapeHtml(st.sub)}</div>
          </div>
        `;
      }).join('');

      const logEl = document.getElementById('tracker-updates-log');
      logEl.innerHTML = order.updates.map((u) => `
        <li class="p-3 rounded-lg bg-slate-50 border border-slate-200 text-xs">
          <div class="font-mono text-[11px] text-orange-600 font-bold">${escapeHtml(u.time)}</div>
          <div class="text-slate-800 mt-0.5">${escapeHtml(u.note)}</div>
        </li>
      `).join('');
    }

    function copyOrderSummary() {
      const o = orders[selectedOrderId];
      if (!o) return;
      const summary = `UFACTORY #${o.id} (${o.product}) | Route: Shenzhen HQ -> UFACTORY U.S. (${US_FACILITY.address}) -> ${o.destination} | Status: ${o.status} (Stage ${o.stage}/${STAGES.length}) | Serial #: ${o.trackingNumber} | Control Box: ${o.controlBoxSN} (IP: ${o.ipAddress}) | Courier: ${o.carrier} (${o.awb}) | Carton: ${o.cartonBox} | ETA: ${o.eta}`;
      if (navigator.clipboard?.writeText) navigator.clipboard.writeText(summary).catch(() => {});
      showToast('Shipping summary copied');
    }

    // ==================== UFACTORY ai CHAT ====================
    function ensureOrderChatHistory(orderId) {
      const o = orders[orderId];
      if (!o) return;
      if (!chatHistories[orderId]) {
        const hubInfo = getUsHubStatusInfo(o);
        chatHistories[orderId] = [{
          sender: 'ai',
          time: 'Synced',
          text: `Synced with Order #${o.id} (${o.product}) — Serial # ${o.trackingNumber}.\nStatus: ${o.status} (Stage ${o.stage}/${STAGES.length}) • ${hubInfo.receivedText}.\nRoute: Shenzhen HQ → UFACTORY U.S. (${US_FACILITY.address}) → Customer. Ask about U.S. facility arrival, courier AWB, or hardware specs.`,
        }];
      }
    }

    function setChatMode(mode) { chatMode = mode; renderChat(); }

    function renderChat() {
      const order = orders[selectedOrderId];
      if (!order) return;
      ensureOrderChatHistory(order.id);

      const aiBtn = document.getElementById('mode-btn-ai');
      const humanBtn = document.getElementById('mode-btn-human');
      if (aiBtn && humanBtn) {
        aiBtn.className = chatMode === 'ai'
          ? 'uf-orange py-1.5 px-2 text-xs font-bold rounded-md text-white transition-all cursor-pointer text-center'
          : 'py-1.5 px-2 text-xs font-medium rounded-md text-slate-300 hover:text-white cursor-pointer text-center';
        humanBtn.className = chatMode === 'human'
          ? 'uf-orange py-1.5 px-2 text-xs font-bold rounded-md text-white transition-all cursor-pointer text-center'
          : 'py-1.5 px-2 text-xs font-medium rounded-md text-slate-300 hover:text-white cursor-pointer text-center';
      }

      const banner = document.getElementById('chat-sync-banner');
      if (banner) {
        const displayStatus = /^in stock$/i.test(order.status) ? 'At U.S. Hub (NYC)' : order.status;
        banner.innerHTML = `
          <span class="truncate text-slate-200 font-medium">#${escapeHtml(order.id)} • SN: ${escapeHtml(order.trackingNumber)}</span>
          <span class="shrink-0 px-2 py-0.5 rounded text-[10px] font-bold ${/delay|missing/i.test(order.status) ? 'uf-orange text-white' : 'bg-slate-700 text-orange-300'}">${escapeHtml(displayStatus)}</span>
        `;
      }

      const msgContainer = document.getElementById('chat-messages');
      if (!msgContainer) return;

      msgContainer.innerHTML = chatHistories[order.id].map((m) => {
        const isUser = m.sender === 'user';
        const isHuman = m.sender === 'human';
        const bubbleClass = isUser
          ? 'ml-auto bg-slate-900 text-white'
          : isHuman
          ? 'uf-orange-soft mr-auto text-slate-900 border border-orange-300'
          : 'mr-auto bg-white text-slate-800 border border-slate-200';
        const label = isUser ? 'You' : isHuman ? 'UFACTORY Agent' : 'UFACTORY ai';

        return `
          <div class="max-w-[88%] rounded-xl px-3.5 py-2.5 text-xs sm:text-sm shadow-xs ${bubbleClass}">
            <div class="flex items-center justify-between gap-3 text-[10px] font-mono ${isUser ? 'text-slate-400' : 'text-slate-500'} mb-1">
              <span class="font-bold ${isUser ? 'text-orange-400' : 'text-slate-700'}">${label}</span>
              <span>${escapeHtml(m.time)}</span>
            </div>
            <p class="leading-relaxed whitespace-pre-line">${escapeHtml(m.text)}</p>
          </div>
        `;
      }).join('');

      msgContainer.scrollTop = msgContainer.scrollHeight;
    }

    function generateAiReply(prompt, order) {
      const q = prompt.toLowerCase().trim();
      const hubInfo = getUsHubStatusInfo(order);

      if (/^(hi|hello|hey|good morning|good afternoon|good evening)[\s!.,?]*$/i.test(q)) {
        return `Hi! I'm UFACTORY ai. I have Order #${order.id} (Serial # ${order.trackingNumber}) pulled up—how can I help with its U.S. facility status, shipping timeline, or hardware info?`;
      }
      if (
        q.includes('new york') || q.includes('nyc') || q.includes('u.s.') || q.includes('us ') ||
        q.includes('america') || q.includes('facility') || q.includes('hub') || q.includes('address') ||
        q.includes('location') || q.includes('38th') || q.includes('direct') || q.includes('china')
      ) {
        return `UFACTORY HQ in Shenzhen, China ships orders first to our American facility at ${US_FACILITY.address}, and from there to your final address.\n\nFor Order #${order.id}: ${hubInfo.receivedText} (Stage ${order.stage}/${STAGES.length}).\n${hubInfo.desc}`;
      }
      if (q.includes('serial') || q.includes('control') || q.includes('ip') || q.includes('hardware') || q.includes('spec')) {
        return `Hardware details for #${order.id} (${order.product}):\n• Serial #: ${order.trackingNumber}\n• Control Box SN: ${order.controlBoxSN}\n• Control Box IP: ${order.ipAddress}\n• Carton Box #: ${order.cartonBox}`;
      }
      if (q.includes('courier') || q.includes('carton') || q.includes('awb') || q.includes('fedex') || q.includes('dhl') || q.includes('ups') || q.includes('track')) {
        return `Order #${order.id} is assigned to ${order.carrier} (AWB: ${order.awb}), Carton Box: ${order.cartonBox}, Serial #: ${order.trackingNumber}. Ship Date from Shenzhen HQ to UFACTORY U.S. (${US_FACILITY.short}): ${order.shipDate}.`;
      }
      if (q.includes('delay') || q.includes('missing') || q.includes('lost') || q.includes('late')) {
        if (order.delayReason || /delay|missing/i.test(order.status)) {
          return `Order #${order.id} is currently marked "${order.status}". Details: ${order.delayReason || order.notes || 'Under operations review'}.`;
        }
        return `Order #${order.id} has no delay or missing alert flagged. Status: ${order.status} (${order.eta}).`;
      }
      if (q.includes('arrive') || q.includes('eta') || q.includes('when') || q.includes('delivery') || q.includes('status')) {
        return `Order #${order.id} (${order.product}) is at Stage ${order.stage}/${STAGES.length} (${STAGES[order.stage - 1]?.label}).\n• U.S. Hub (${US_FACILITY.short}): ${hubInfo.receivedText}\n• Timing: ${order.eta}.`;
      }
      return `For #${order.id} (${order.product} • SN: ${order.trackingNumber}), status is "${order.status}" — ${hubInfo.receivedText}. Route: Shenzhen HQ → UFACTORY U.S. (${US_FACILITY.address}) → Customer. Ask about U.S. facility status, serial/IP details, carton #, or switch to Human Agent.`;
    }

    function sendMessageText(text) {
      const trimmed = (text || '').trim();
      if (!trimmed) return;
      const order = orders[selectedOrderId];
      if (!order) return;
      ensureOrderChatHistory(order.id);

      const nowTime = new Date().toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' });
      chatHistories[order.id].push({ sender: 'user', time: nowTime, text: trimmed });

      const wantsHuman = trimmed.toLowerCase().includes('human agent') || chatMode === 'human';
      if (wantsHuman) {
        chatMode = 'human';
        adminAlerts.unshift({
          id: `ALT-${Date.now().toString().slice(-4)}`,
          orderId: order.id,
          customer: order.email,
          type: 'Human Escalation',
          status: order.status,
          message: trimmed,
          timestamp: nowTime,
          resolved: false,
        });
        chatHistories[order.id].push({
          sender: 'ai',
          time: nowTime,
          text: `Routed to the Owner / Admin Shipping Control queue for #${order.id} (SN: ${order.trackingNumber}).`,
        });
        updateAdminBadge();
        showToast('Escalated to Owner / Admin queue');
      } else {
        chatHistories[order.id].push({ sender: 'ai', time: nowTime, text: generateAiReply(trimmed, order) });
      }

      renderChat();
      if (currentView === 'admin' && isAdminAuthenticated) renderAdmin();
    }

    function sendQuickReply(prompt) { sendMessageText(prompt); }

    function handleChatSubmit(event) {
      event.preventDefault();
      const input = document.getElementById('chat-input');
      if (!input) return;
      const val = input.value;
      input.value = '';
      sendMessageText(val);
    }

    // ==================== ADMIN DASHBOARD ====================
    function updateAdminBadge() {
      const openCount = adminAlerts.filter((a) => !a.resolved).length;
      const badge = document.getElementById('nav-alert-badge');
      const kpiOpen = document.getElementById('kpi-open-alerts');
      if (badge) badge.textContent = String(openCount);
      if (kpiOpen) kpiOpen.textContent = String(openCount);
    }

    function renderAdmin() {
      if (!isAdminAuthenticated) return;

      const allOrders = Object.values(orders);
      document.getElementById('kpi-active-orders').textContent = String(allOrders.length);
      document.getElementById('kpi-ontheway-orders').textContent = String(allOrders.filter(o => /on the way/i.test(o.status)).length);
      document.getElementById('kpi-pending-orders').textContent = String(allOrders.filter(o => /pending/i.test(o.status)).length);
      updateAdminBadge();

      const adminQ = (document.getElementById('admin-search-input')?.value || '').trim().toLowerCase();
      const visible = allOrders.filter(o =>
        !adminQ ||
        o.id.toLowerCase().includes(adminQ) ||
        o.trackingNumber.toLowerCase().includes(adminQ) ||
        o.product.toLowerCase().includes(adminQ) ||
        o.status.toLowerCase().includes(adminQ)
      ).slice(0, 100);

      const tbody = document.getElementById('admin-orders-tbody');
      tbody.innerHTML = visible.map((o) => `
        <tr class="bg-white hover:bg-slate-50">
          <td class="py-3 px-4">
            <div class="font-mono font-bold text-slate-900">#${escapeHtml(o.id)}</div>
            <div class="text-xs text-slate-600">${escapeHtml(o.product)}</div>
            <div class="text-[10px] font-mono text-slate-400">Carton: ${escapeHtml(o.cartonBox)}</div>
          </td>
          <td class="py-3 px-4">
            <select id="admin-stage-${escapeHtml(o.id)}" class="px-2.5 py-1.5 text-xs bg-white border border-slate-300 rounded-lg">
              ${STAGES.map((s) => `<option value="${s.id}" ${s.id === o.stage ? 'selected' : ''}>${s.id}. ${escapeHtml(s.label)}</option>`).join('')}
            </select>
          </td>
          <td class="py-3 px-4 space-y-1">
            <input id="admin-carrier-${escapeHtml(o.id)}" type="text" value="${escapeHtml(o.carrier)}" class="block w-40 px-2 py-1 text-xs bg-white border border-slate-300 rounded" />
            <input id="admin-tracking-${escapeHtml(o.id)}" type="text" value="${escapeHtml(o.trackingNumber)}" class="block w-40 px-2 py-1 text-xs font-mono bg-white border border-slate-300 rounded" />
          </td>
          <td class="py-3 px-4">
            <select id="admin-status-${escapeHtml(o.id)}" class="px-2.5 py-1.5 text-xs bg-white border border-slate-300 rounded-lg">
              <option value="Pending Shipping" ${/pending/i.test(o.status) ? 'selected' : ''}>Pending Shipping</option>
              <option value="On the way" ${/on the way/i.test(o.status) ? 'selected' : ''}>On the way (to NYC Hub)</option>
              <option value="In Stock" ${/in stock/i.test(o.status) ? 'selected' : ''}>In Stock (At UFACTORY U.S.)</option>
              <option value="Shipped to Customer" ${/shipped to customer/i.test(o.status) ? 'selected' : ''}>Shipped to Customer (from NYC)</option>
              <option value="Delivered" ${/delivered/i.test(o.status) ? 'selected' : ''}>Delivered to Customer</option>
              <option value="Slight Delay" ${/delay/i.test(o.status) ? 'selected' : ''}>Slight Delay</option>
              <option value="Missing" ${/missing/i.test(o.status) ? 'selected' : ''}>Missing</option>
            </select>
          </td>
          <td class="py-3 px-4">
            <input id="admin-eta-${escapeHtml(o.id)}" type="text" value="${escapeHtml(o.eta)}" class="px-2.5 py-1.5 text-xs font-mono bg-white border border-slate-300 rounded-lg w-48" />
          </td>
          <td class="py-3 px-4 text-right">
            <button type="button" onclick="updateOrderRow('${escapeHtml(o.id)}')" class="uf-orange px-3 py-1.5 text-white text-xs font-bold rounded-lg transition-all cursor-pointer">
              Save &amp; Sync
            </button>
          </td>
        </tr>
      `).join('');

      const alertsEl = document.getElementById('admin-alerts-list');
      alertsEl.innerHTML = adminAlerts.map((alert) => `
        <div class="p-4 sm:px-5 flex flex-col lg:flex-row lg:items-center justify-between gap-3 ${alert.resolved ? 'bg-slate-50 opacity-70' : 'bg-white'}">
          <div class="space-y-1">
            <div class="flex flex-wrap items-center gap-2 text-xs">
              <span class="font-mono font-bold text-slate-900">#${escapeHtml(alert.orderId)}</span>
              <span class="px-2 py-0.5 rounded-full font-mono text-[10px] font-bold ${alert.resolved ? 'bg-slate-200 text-slate-600' : 'uf-orange text-white'}">${alert.resolved ? 'Resolved' : escapeHtml(alert.type)}</span>
              <span class="text-slate-600">${escapeHtml(alert.customer)}</span>
              <span class="font-mono text-[11px] text-slate-400">${escapeHtml(alert.timestamp)}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-800">${escapeHtml(alert.message)}</p>
          </div>
          <div class="flex flex-wrap items-center gap-2 shrink-0">
            <input id="reply-input-${escapeHtml(alert.id)}" type="text" placeholder="Type shipping reply..." class="px-2.5 py-1.5 text-xs bg-white border border-slate-300 rounded-lg w-48 sm:w-56" />
            <button type="button" onclick="replyToAlert('${escapeHtml(alert.id)}')" class="uf-orange px-3 py-1.5 text-white text-xs font-bold rounded-lg cursor-pointer">Send Reply</button>
            ${!alert.resolved ? `<button type="button" onclick="resolveAlert('${escapeHtml(alert.id)}')" class="gloss-gray px-2.5 py-1.5 text-slate-700 border border-slate-300 text-xs font-semibold rounded-lg cursor-pointer">Resolve</button>` : ''}
          </div>
        </div>
      `).join('');
    }

    function toggleNewOrderForm() {
      if (!isAdminAuthenticated) return;
      document.getElementById('new-order-form')?.classList.toggle('hidden');
    }

    function createNewOrder(event) {
      event.preventDefault();
      if (!isAdminAuthenticated) return;

      const rawId = document.getElementById('new-order-id').value.trim().toUpperCase().replace(/^#/, '');
      const product = document.getElementById('new-order-product').value;
      const email = document.getElementById('new-order-email').value.trim();
      const dest = document.getElementById('new-order-dest').value.trim();
      const tracking = document.getElementById('new-order-tracking').value.trim().toUpperCase();
      if (!rawId || !email || !dest || !tracking) return;

      orders[rawId] = {
        id: rawId,
        product,
        email,
        origin: 'Shenzhen HQ, China',
        usHub: `${US_FACILITY.name} (${US_FACILITY.address})`,
        destination: dest,
        carrier: 'FedEx',
        awb: 'Pending AWB',
        trackingNumber: tracking,
        controlBoxSN: '—',
        ipAddress: '—',
        cartonBox: '—',
        orderDate: new Date().toISOString().slice(0, 10),
        shipDate: '—',
        recvDate: '—',
        stage: 2,
        status: 'Pending Shipping',
        eta: 'Awaiting Shenzhen Dispatch to UFACTORY U.S. (NYC)',
        delayReason: '',
        notes: '',
        updates: [{
          time: 'Just now',
          note: `Order #${rawId} added (Serial #: ${tracking}) at Shenzhen HQ. Scheduled to ship first to ${US_FACILITY.name} (${US_FACILITY.address}) before delivery to ${dest}.`,
        }],
        _usHubMigrated: true,
      };

      persistOrders();
      selectedOrderId = rawId;
      ensureOrderChatHistory(rawId);
      document.getElementById('new-order-form').reset();
      document.getElementById('new-order-form').classList.add('hidden');
      updateHeaderCount();
      renderStatusFilters();
      renderOrderDirectory();
      renderAdmin();
      showToast(`Order #${rawId} (SN: ${tracking}) added & synced`);
    }

    function updateOrderRow(orderId) {
      if (!isAdminAuthenticated) return;
      const order = orders[orderId];
      if (!order) return;

      order.stage = Number(document.getElementById(`admin-stage-${orderId}`)?.value || order.stage);
      order.carrier = (document.getElementById(`admin-carrier-${orderId}`)?.value || order.carrier).trim();
      order.trackingNumber = (document.getElementById(`admin-tracking-${orderId}`)?.value || order.trackingNumber).trim();
      order.status = document.getElementById(`admin-status-${orderId}`)?.value || order.status;
      order.eta = (document.getElementById(`admin-eta-${orderId}`)?.value || order.eta).trim();

      order.delayReason = /delay|missing/i.test(order.status)
        ? (order.delayReason || 'Flagged for customs or carrier review by UFACTORY operations.')
        : '';

      const nowTime = new Date().toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' });
      const stageLabel = STAGES[order.stage - 1]?.label || `Stage ${order.stage}`;
      order.updates.unshift({
        time: nowTime,
        note: `Owner updated status to "${order.status}" (Stage ${order.stage}/${STAGES.length}: ${stageLabel}). Courier: ${order.carrier} | Serial #: ${order.trackingNumber} | ETA: ${order.eta}.`,
      });

      persistOrders();
      ensureOrderChatHistory(orderId);
      chatHistories[orderId].push({
        sender: 'ai',
        time: nowTime,
        text: `Live update for #${orderId} (SN: ${order.trackingNumber}): Status is now "${order.status}" (Stage ${order.stage}/${STAGES.length} — ${stageLabel}). ${order.eta}.`,
      });

      renderStatusFilters();
      renderOrderDirectory();
      renderAdmin();
      if (selectedOrderId === orderId) {
        renderTracker();
        renderChat();
      }
      showToast(`Order #${orderId} synced to Customer View`);
    }

    function replyToAlert(alertId) {
      if (!isAdminAuthenticated) return;
      const alertObj = adminAlerts.find((a) => a.id === alertId);
      const input = document.getElementById(`reply-input-${alertId}`);
      const text = (input?.value || '').trim();
      if (!alertObj || !text) return showToast('Enter a reply message first');

      const nowTime = new Date().toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' });
      ensureOrderChatHistory(alertObj.orderId);
      chatHistories[alertObj.orderId].push({ sender: 'human', time: nowTime, text });
      alertObj.resolved = true;
      if (input) input.value = '';
      renderAdmin();
      if (selectedOrderId === alertObj.orderId) renderChat();
      showToast(`Reply sent to #${alertObj.orderId}`);
    }

    function resolveAlert(alertId) {
      if (!isAdminAuthenticated) return;
      const alertObj = adminAlerts.find((a) => a.id === alertId);
      if (!alertObj) return;
      alertObj.resolved = true;
      renderAdmin();
      showToast('Alert resolved');
    }

    function renderFAQs() {
      const searchVal = (document.getElementById('faq-search-input')?.value || '').trim().toLowerCase();
      const categories = ['All', ...new Set(faqs.map((f) => f.category))];

      const pillsEl = document.getElementById('faq-category-pills');
      if (pillsEl) {
        pillsEl.innerHTML = categories.map((cat) => `
          <button type="button" onclick="selectFaqCategory('${escapeHtml(cat)}')" class="px-3 py-1 rounded-full text-xs font-bold border transition-all cursor-pointer ${cat === selectedFaqCategory ? 'uf-orange text-white border-orange-500' : 'gloss-gray text-slate-700 border-slate-300'}">${escapeHtml(cat)}</button>
        `).join('');
      }

      const filtered = faqs.filter((item) => {
        const matchesCat = selectedFaqCategory === 'All' || item.category === selectedFaqCategory;
        const matchesSearch = !searchVal || item.question.toLowerCase().includes(searchVal) || item.answer.toLowerCase().includes(searchVal);
        return matchesCat && matchesSearch;
      });

      const listEl = document.getElementById('faq-list');
      listEl.innerHTML = filtered.map((item) => {
        const isOpen = openFaqIds.has(item.id) || Boolean(searchVal);
        return `
          <div class="bg-white border border-slate-200 rounded-xl shadow-xs overflow-hidden">
            <button type="button" onclick="toggleFaq(${item.id})" class="w-full px-5 py-4 text-left flex items-start justify-between gap-4 hover:bg-slate-50 cursor-pointer">
              <div>
                <span class="gloss-gray font-mono text-[10px] font-bold uppercase px-2 py-0.5 rounded text-slate-700 border border-slate-300">${escapeHtml(item.category)}</span>
                <h3 class="text-sm font-bold text-slate-900 mt-1.5">${escapeHtml(item.question)}</h3>
              </div>
              <span class="font-mono text-orange-600 font-bold text-base shrink-0">${isOpen ? '−' : '+'}</span>
            </button>
            ${isOpen ? `<div class="px-5 pb-4 pt-2 text-xs sm:text-sm text-slate-700 border-t border-slate-100 leading-relaxed">${escapeHtml(item.answer)}</div>` : ''}
          </div>
        `;
      }).join('');
    }

    function selectFaqCategory(cat) { selectedFaqCategory = cat; renderFAQs(); }
    function toggleFaq(id) { openFaqIds.has(id) ? openFaqIds.delete(id) : openFaqIds.add(id); renderFAQs(); }

    document.addEventListener('DOMContentLoaded', () => {
      loadOrders();
      if (!orders[selectedOrderId]) selectedOrderId = Object.keys(orders)[0];
      updateHeaderCount();
      updateClocks();
      setInterval(updateClocks, 30000);
      syncAdminAccessUI();
      switchView(currentView);
    });
    </script>
</body>
</html>
