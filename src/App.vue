<template>
  <div class="min-h-screen bg-zinc-900 flex items-center justify-center p-4 font-mono select-none">
    <div class="max-w-md w-full bg-zinc-800 p-8 rounded-2xl shadow-[0_0_40px_rgba(0,0,0,0.5)] border border-zinc-700 text-center flex flex-col items-center">
      
      <div class="mb-8 w-full">
        <h2 class="text-xl text-zinc-300 mb-4 tracking-widest uppercase">Prueba de Sincronización</h2>
        <p class="text-sm text-zinc-400">
          Mantén presionado el sensor de abajo por <strong class="text-white text-lg font-bold">exactamente {{ targetSeconds }} segundos</strong>.
        </p>
        <p class="text-xs text-zinc-500 mt-2">
          Margen de error permitido: ±{{ tolerance }}s
        </p>
      </div>

      <div 
        class="h-24 w-full bg-black rounded-lg border-2 mb-8 flex items-center justify-center overflow-hidden relative transition-colors duration-300"
        :class="{
          'border-zinc-700': !isHolding && !isVerified,
          'border-amber-500 shadow-[0_0_20px_rgba(245,158,11,0.2)]': isHolding && currentTime < blindThreshold,
          'border-red-900': isHolding && currentTime >= blindThreshold,
          'border-emerald-500 shadow-[0_0_30px_rgba(16,185,129,0.4)]': isVerified
        }"
      >
        <div v-if="currentTime < blindThreshold || isVerified" class="text-4xl font-bold transition-opacity" :class="isVerified ? 'text-emerald-400' : 'text-amber-400'">
          {{ currentTime.toFixed(3) }}s
        </div>
        
        <div v-else class="text-2xl text-red-600 font-bold animate-pulse tracking-widest">
          XXXXXXXXXXX
        </div>
      </div>

      <div class="h-8 mb-4 w-full">
        <p v-if="message" class="text-sm font-bold animate-bounce" :class="isVerified ? 'text-emerald-400' : 'text-red-400'">
          {{ message }}
        </p>
      </div>

      <button
        class="w-full h-32 rounded-xl transition-all duration-150 relative overflow-hidden group mb-6"
        :class="{
          'bg-emerald-600 cursor-default': isVerified,
          'bg-zinc-700 hover:bg-zinc-600 active:bg-zinc-500 active:scale-[0.98] cursor-pointer shadow-[0_8px_0_rgb(63,63,70)] active:shadow-[0_0_0_rgb(63,63,70)] active:translate-y-2': !isVerified
        }"
        @mousedown="startHolding"
        @mouseup="stopHolding"
        @mouseleave="stopHolding"
        @touchstart.prevent="startHolding"
        @touchend.prevent="stopHolding"
        :disabled="isVerified"
      >
        <div 
          class="absolute inset-0 bg-white/10 scale-0 opacity-0 group-active:scale-150 group-active:opacity-100 transition-all duration-700 rounded-full"
        ></div>

        <span class="relative z-10 text-xl font-bold tracking-widest" :class="isVerified ? 'text-white' : 'text-zinc-300'">
          {{ isVerified ? 'SINCRONIZADO' : 'INICIAR' }}
        </span>
      </button>

      <button
        @click="resetCaptcha"
        class="text-sm font-bold tracking-wider uppercase transition-colors px-4 py-2 rounded-lg"
        :class="isVerified ? 'text-zinc-900 bg-emerald-500 hover:bg-emerald-400' : 'text-zinc-500 hover:text-zinc-300 hover:bg-zinc-700'"
      >
        [ Intentar de nuevo ]
      </button>

    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';

// --- CONFIGURACIÓN ---
const targetSeconds = ref(0);
const tolerance = 0.08; // +/- 80 milisegundos de margen de error
const blindThreshold = 1.0; // A partir de qué segundo desaparece el cronómetro

// --- ESTADO ---
const isHolding = ref(false);
const isVerified = ref(false);
const currentTime = ref(0);
const lastAttempt = ref<number | null>(null);
const message = ref('');

let startTime = 0;
let animationFrame: number;

// Genera un tiempo objetivo aleatorio entre 2.50 y 4.50 segundos
const generateTarget = () => {
  targetSeconds.value = Number((Math.random() * 2 + 2.5).toFixed(2));
};

const updateTimer = () => {
  if (!isHolding.value) return;
  
  const now = performance.now();
  currentTime.value = (now - startTime) / 1000;
  
  animationFrame = requestAnimationFrame(updateTimer);
};

const startHolding = () => {
  if (isVerified.value) return;
  
  isHolding.value = true;
  message.value = '';
  lastAttempt.value = null;
  startTime = performance.now();
  
  animationFrame = requestAnimationFrame(updateTimer);
};

const stopHolding = () => {
  if (!isHolding.value || isVerified.value) return;
  
  isHolding.value = false;
  cancelAnimationFrame(animationFrame);
  
  const finalTime = currentTime.value;
  lastAttempt.value = Number(finalTime.toFixed(3));
  
  // Validar si está dentro del margen de tolerancia
  const diff = finalTime - targetSeconds.value;
  
  if (Math.abs(diff) <= tolerance) {
    isVerified.value = true;
    message.value = '¡Precisión sobrehumana! Acceso concedido.';
  } else {
    // Fracasó, calcular el feedback
    const diffAbs = Math.abs(diff).toFixed(3);
    if (diff < 0) {
      message.value = `Demasiado rápido. Te faltaron ${diffAbs}s.`;
    } else {
      message.value = `Demasiado lento. Te pasaste por ${diffAbs}s.`;
    }
    // Reiniciamos el reloj visualmente, pero mantenemos la meta actual
    currentTime.value = 0;
  }
};

// Reinicia todo el sistema para un nuevo intento limpio
const resetCaptcha = () => {
  isHolding.value = false;
  isVerified.value = false;
  currentTime.value = 0;
  message.value = '';
  lastAttempt.value = null;
  cancelAnimationFrame(animationFrame);
  generateTarget(); // Genera un nuevo tiempo a adivinar
};

onMounted(() => {
  generateTarget();
});
</script>

