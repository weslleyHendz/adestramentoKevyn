<template>
  <q-item clickable tag="a" :href="link" class="ks-link">
    <q-item-section v-if="icon" avatar>
      <q-icon :name="icon" color="accent" />
    </q-item-section>

    <q-item-section>
      <q-item-label>{{ title }}</q-item-label>
      <q-item-label caption>
        {{ caption }}
      </q-item-label>
    </q-item-section>
  </q-item>
</template>

<script>
import { defineComponent } from "vue";

export default defineComponent({
  name: "EssentialLink",
  props: {
    title: {
      type: String,
      required: true,
    },

    caption: {
      type: String,
      default: "",
    },

    link: {
      type: String,
      default: "#",
    },

    icon: {
      type: String,
      default: "",
    },
  },
});
</script>

<style lang="scss" scoped>
.ks-link {
  border-radius: 10px;
  margin-bottom: 2px;
  font-weight: 500;
  color: var(--ks-grafite);

  &:hover {
    background: rgba(200, 129, 47, 0.1);
  }
}
</style>
