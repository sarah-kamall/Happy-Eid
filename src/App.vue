<script setup>
import { ref } from "vue";
const showModal = ref(true);
const showAnimation = ref(false);
import confetti from "canvas-confetti";
import Modal from "./components/Modal.vue";
function acceptEid() {
  showModal.value = false;
  showAnimation.value = true;
  const colors = ["#10b981", "#fbbf24", "#ffffff"];
  confetti({
    particleCount: 150,
    spread: 70,
    origin: { y: 0.6 },
    colors: colors,
  });
  setTimeout(() => {
    confetti({
      particleCount: 100,
      angle: 60,
      spread: 55,
      origin: { x: 0 },
      colors: colors,
    });
    confetti({
      particleCount: 100,
      angle: 120,
      spread: 55,
      origin: { x: 1 },
      colors: colors,
    });
  }, 200);
}
</script>

<template>
  <main
    class="min-h-dvh flex flex-col items-center justify-center overflow-hidden bg-radial from-stone-400 from-30% to-white to-75%"
  >
    <div
      v-if="showAnimation"
      class="absolute inset-0 z-0 opacity-80 pointer-events-none transition-opacity duration-1000"
    >
      <div class="absolute top-10 left-10 text-6xl animate-pulse">🌙</div>
      <div class="absolute bottom-20 right-20 text-4xl animate-bounce">⭐</div>
      <div class="absolute top-1/4 right-10 text-2xl">✨</div>
    </div>
    <Transition name="fade">
      <Modal @accept="acceptEid" v-if="showModal"> </Modal>
    </Transition>
    <Transition name="reveal">
      <div v-if="showAnimation" class="z-10 flex flex-col items-center">
        <h1
          class="text-7xl md:text-9xl font-black text-transparent bg-clip-text bg-gradient-to-b from-yellow-200 via-yellow-500 to-yellow-700 drop-shadow-2xl"
        >
          HAPPY EID!
        </h1>
        <div
          class="mt-12 flex flex-col items-center text-center animate-bounce"
        >
          <div class="text-8xl drop-shadow-lg">🍪🍪🍪🍪</div>
          <span class="text-3xl font-medium text-brown-800 mb-2 mt-2">
            Get me some cookies please
          </span>
        </div>
      </div>
    </Transition>
  </main>
</template>
<style scoped>
.modal-leave-active {
  transition: all 0.5s ease;
}
.modal-leave-to {
  opacity: 0;
  transform: translateY(100px);
}

.reveal-enter-active {
  transition: all 1s cubic-bezier(0.34, 1.56, 0.64, 1);
  transition-delay: 0.3s;
}
.reveal-enter-from {
  opacity: 0;
  transform: scale(0.5);
}
</style>
