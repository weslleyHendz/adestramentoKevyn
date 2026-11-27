<template>
  <q-page>
    <section class="ks-hero text-areia">
      <div class="ks-hero__inner">
        <div class="ks-eyebrow">Adestramento</div>
        <h1 class="ks-hero__title">Obediência Básica</h1>
        <p class="ks-hero__text">
          Um cão educado e confiante, vivendo em harmonia com a sua família.
        </p>
      </div>
      <img class="ks-hero__mark" src="brand/symbol.svg" alt="" />
    </section>

    <div class="q-pa-lg ks-cards">
      <div class="row q-col-gutter-lg">
      <div v-for="item in pilares" :key="item.titulo" class="col-12 col-sm-6 col-lg-3">
        <div class="ks-card q-pa-lg full-height">
          <div class="ks-icon-badge">
            <q-icon :name="item.icone" size="32px" />
          </div>
          <div class="text-h6 q-mt-md q-mb-sm">{{ item.titulo }}</div>
          <div class="ks-card__text">{{ item.texto }}</div>
        </div>
      </div>
      </div>
    </div>
  </q-page>
</template>

<script>
export default {
  setup() {
    const textos = {
      obedienciaBasica:
        "A obediência básica é o mínimo necessário para seu cão poder participar em harmonia da rotina em família.",
      vinculo:
        "O vínculo entre o humano e o cão é a base de tudo. Um vínculo concreto é formado por confiança, respeito e reforços positivos.",
      saudeFisica: "Em manutenção",
    };

    return {
      pilares: [
        { titulo: "Obediência Básica", icone: "pets", texto: textos.obedienciaBasica },
        { titulo: "Vínculo", icone: "favorite", texto: textos.vinculo },
        { titulo: "Saúde Física", icone: "directions_run", texto: textos.saudeFisica },
        { titulo: "Saúde Mental", icone: "psychology", texto: textos.saudeFisica },
      ],
    };
  },
};
</script>
<style lang="scss" scoped>
.ks-hero {
  position: relative;
  overflow: hidden;
  background: var(--ks-grafite);
  padding: 56px 24px 64px;

  &__inner {
    position: relative;
    z-index: 1;
    max-width: 1100px;
    margin: 0 auto;
  }
  &__title {
    margin: 8px 0 12px;
    font-size: clamp(32px, 5vw, 52px);
    line-height: 1.1;
  }
  &__text {
    max-width: 520px;
    font-size: 18px;
    opacity: 0.85;
    margin: 0;
  }
  &__mark {
    position: absolute;
    right: -40px;
    bottom: -60px;
    width: 280px;
    opacity: 0.9;
  }
}
@media (max-width: 599px) {
  .ks-hero__mark {
    display: none;
  }
}
.ks-cards {
  max-width: 1200px;
  margin: 0 auto;
}
.ks-card__text {
  color: var(--ks-texto-suave);
  line-height: 1.6;
}
</style>
