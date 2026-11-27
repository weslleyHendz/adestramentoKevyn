<template>
  <router-view />
  <q-btn
    round
    size="lg"
    class="ks-whatsapp"
    style="background: #25d366; color: #fff"
    icon="fab fa-whatsapp"
    aria-label="Falar no WhatsApp"
    type="a"
    href="https://api.whatsapp.com/send?phone=555191622660&text=Oi.%20Eu%20estava%20olhando%20o%20site%20e%20gostaria%20de%20saber%20mais%20sobre%20..."
    target="_blank"
  />
</template>
<script>
import { defineComponent } from "vue";

export default defineComponent({
  name: "App",
});
</script>
