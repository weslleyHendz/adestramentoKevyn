<template>
  <q-layout view="lHh Lpr lFf">
    <q-header class="bg-grafite text-areia ks-header">
      <q-toolbar class="q-py-sm">
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
          class="lt-md"
          @click="toggleLeftDrawer"
        />

        <router-link to="/" class="ks-header__logo">
          <img
            src="brand/logo-horizontal-light.svg"
            alt="Kevyn Silva Adestramento"
          />
        </router-link>
      </q-toolbar>
    </q-header>

    <q-drawer
      v-model="leftDrawerOpen"
      show-if-above
      :width="264"
      class="ks-drawer"
    >
      <div class="text-center q-pt-lg q-pb-md">
        <img src="brand/symbol.svg" alt="" width="72" height="72" />
        <div class="ks-eyebrow q-mt-sm">Adestramento</div>
      </div>
      <q-list class="q-px-sm">
        <EssentialLink
          v-for="link in essentialLinks"
          :key="link.title"
          v-bind="link"
        />
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script>
import EssentialLink from "components/EssentialLink.vue";

const linksList = [
  {
    title: "Página Inicial",
    icon: "input",
    link: "/",
  },
  {
    title: "Obedência Básica",
    icon: "pets",
    link: "/#/obediencia-basica",
  },
  {
    title: "Hospedagem",
    icon: "home",
    link: "/#/manutencao",
  },
  {
    title: "Produtos",
    icon: "shopping_cart",
    link: "/#/manutencao",
  },
  {
    title: "Instagram",
    icon: "fab fa-instagram",
    link: "https://instagram.com/adestramentokevyn",
  },
];

import { defineComponent, ref } from "vue";

export default defineComponent({
  name: "MainLayout",

  components: {
    EssentialLink,
  },

  setup() {
    const leftDrawerOpen = ref(false);

    return {
      essentialLinks: linksList,
      leftDrawerOpen,
      toggleLeftDrawer() {
        leftDrawerOpen.value = !leftDrawerOpen.value;
      },
    };
  },
});
</script>

<style lang="scss" scoped>
.ks-header {
  border-bottom: 3px solid var(--ks-caramelo);
}
.ks-header__logo {
  display: flex;
  align-items: center;
  margin-left: 8px;

  img {
    height: 46px;
    width: auto;
  }
}
.ks-drawer {
  background: #fff;
  border-right: 1px solid var(--ks-borda);
}
</style>
