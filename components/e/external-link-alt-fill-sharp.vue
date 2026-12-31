<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ayupx7lwe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:external-link-alt-fill-sharp" /></template>
<style>
.ayupx7lwe {
  fill: currentColor;
  d: path("M12 18.414V15a3 3 0 0 0-3-3H5.586l-1.293-1.293A1 1 0 0 1 4 10V5a1 1 0 0 1 1-1h14a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1h-5a1 1 0 0 1-.707-.293ZM4 14h5a1 1 0 0 1 1 1v5a1 1 0 0 1-2 0v-2.586l-4.293 4.293a.999.999 0 1 1-1.414-1.414L6.586 16H4a1 1 0 0 1 0-2");
}

</style>
