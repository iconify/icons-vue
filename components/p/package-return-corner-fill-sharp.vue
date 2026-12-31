<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uylysgrqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-return-corner-fill-sharp" /></template>
<style>
.uylysgrqm {
  fill: currentColor;
  d: path("M20.618 7H3.382l1.724-3.447A1 1 0 0 1 6 3h12c.379 0 .725.214.894.553ZM20 12h-3.009a3 3 0 0 0-2.116.875l-3 3A3 3 0 0 0 11 17.988v.03a2.9 2.9 0 0 0 .396 1.483A1 1 0 0 1 10.529 21H4a1 1 0 0 1-1-1V9h18v2a1 1 0 0 1-1 1m2 3v3a1 1 0 0 1-1 1h-4.586l1.293 1.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414L16.414 17H20v-2a1 1 0 0 1 2 0");
}

</style>
