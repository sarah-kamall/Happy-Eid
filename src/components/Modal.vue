<script setup>
const emits = defineEmits(["accept", "decline"]);
</script>
<template>
  <Teleport to="body">
    <div
      id="overlay"
      class="fixed bottom-0 left-0 right-0 p4 sm:p-8 backdrop-blur-md flex items-center justify-center"
    >
      <div
        class="flex flex-col sm:flex-row items-center justify-between gap-6 bg-white/80 backdrop-blur-xl rounded-3xl border border-emerald-100/50 p-6 shadow-[0_20px_50px_rgba(0,0,0,0.2)]"
      >
        <h1 class="text-lg font-bold text-emerald-950">
          Do you accept cookies 🍪?
        </h1>
        <button
          @click="emits('accept')"
          class="bg-emerald-600 hover:bg-emerald-700 text-white px-8 py-3 rounded-full font-black transition-all active:scale-95"
        >
          Accept
        </button>
        <button
          @click="emits('decline')"
          class="bg-stone-200 hover:bg-stone-300 text-black px-8 py-3 rounded-full font-black transition-all active:scale-95"
        >
          Decline
        </button>
      </div>
    </div>
  </Teleport>
</template>
