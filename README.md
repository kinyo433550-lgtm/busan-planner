# busan-planner
釜山4天3夜
<transition name="fade">
    <div v-if="showModal" class="fixed inset-0 z-50 flex items-end sm:items-center justify-center">
        <div class="absolute inset-0 bg-black/50 backdrop-blur-sm" @click="showModal = false"></div>
        
        <div class="relative bg-white w-full max-w-lg rounded-t-[32px] sm:rounded-[32px] p-6 shadow-2xl overflow-y-auto max-h-[90vh]">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-xl font-bold text-slate-800">{{ isEditing ? '編輯行程' : '新增行程' }}</h3>
                <button @click="showModal = false" class="text-slate-400 p-2"><i data-lucide="x"></i></button>
            </div>

            <div class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-slate-500 mb-1">分類</label>
                    <select v-model="form.category" class="w-full p-4 bg-slate-50 rounded-2xl border-none focus:ring-2 focus:ring-blue-500">
                        <option>景點</option>
                        <option>住宿</option>
                        <option>美食</option>
                        <option>購物</option>
                        <option>航班</option>
                        <option>其他</option>
                    </select>
                </div>

                <div>
                    <label class="block text-sm font-medium text-slate-500 mb-1">行程名稱</label>
                    <input v-model="form.title" type="text" placeholder="例如：支笏湖" class="w-full p-4 bg-slate-50 rounded-2xl border-none focus:ring-2 focus:ring-blue-500">
                </div>

                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-sm font-medium text-slate-500 mb-1">時間</label>
                        <input v-model="form.time" type="time" class="w-full p-4 bg-slate-50 rounded-2xl border-none focus:ring-2 focus:ring-blue-500">
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-slate-500 mb-1">門票/預算</label>
                        <input v-model="form.price" type="text" placeholder="¥ 0" class="w-full p-4 bg-slate-50 rounded-2xl border-none focus:ring-2 focus:ring-blue-500">
                    </div>
                </div>

                <div>
                    <label class="block text-sm font-medium text-slate-500 mb-1">Google Map 地址/關鍵字</label>
                    <input v-model="form.address" type="text" placeholder="導航用地址" class="w-full p-4 bg-slate-50 rounded-2xl border-none focus:ring-2 focus:ring-blue-500">
                </div>

                <div>
                    <label class="block text-sm font-medium text-slate-500 mb-1">特色 & 備註</label>
                    <textarea v-model="form.note" rows="3" class="w-full p-4 bg-slate-50 rounded-2xl border-none focus:ring-2 focus:ring-blue-500"></textarea>
                </div>

                <div class="flex gap-3 pt-4">
                    <button v-if="isEditing" @click="confirmDelete" class="flex-1 py-4 bg-red-50 text-red-600 font-bold rounded-2xl hover:bg-red-100 transition">
                        刪除
                    </button>
                    <button @click="saveEntry" class="flex-[2] py-4 bg-blue-600 text-white font-bold rounded-2xl shadow-lg shadow-blue-200 hover:bg-blue-700 transition">
                        確認儲存
                    </button>
                </div>
            </div>
        </div>
    </div>
</transition>
