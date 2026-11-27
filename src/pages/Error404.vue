<template>
  <div class="fullscreen bg-grafite text-areia text-center q-pa-md flex flex-center">
    <div>
      <img src="brand/symbol.svg" alt="" width="120" height="120" />
      <div class="ks-display q-mt-lg" style="font-size: 72px; line-height: 1">404</div>
      <div class="text-h6 q-mt-sm" style="opacity: 0.75">
        Ops! Esta página saiu para passear.
      </div>
      <q-btn
        class="q-mt-xl"
        color="accent"
        unelevated
        rounded
        to="/"
        label="Voltar ao início"
        no-caps
      />
    </div>
  </div>
</template>

<script>
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'Error404'
})
</script>
