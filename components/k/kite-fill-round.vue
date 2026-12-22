<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="csgf9wbmr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:kite-fill-round" /></template>
<style>
.csgf9wbmr {
  fill: currentColor;
  d: path("M11 2.572V8H3.25c.205-.379.5-.703.859-.941l6.227-4.151q.312-.21.664-.336M13 8V2.572q.352.127.664.336l6.227 4.151c.359.238.654.562.859.941Zm-2 2v5a1 1 0 0 0 2 0v-5h7.96a2.6 2.6 0 0 1-.667 1.121l-6.172 6.172a3 3 0 0 1-1.121.708c0 .188.033.379.117.549c.08.164.202.303.34.42c.427.36 1.002.551 1.536.685C16.29 19.979 17.669 20 19 20a1 1 0 0 1 0 2c-2.399 0-6.463-.087-7.679-2.57A3.24 3.24 0 0 1 11 18.001a3 3 0 0 1-1.121-.708l-6.172-6.172A2.6 2.6 0 0 1 3.04 10Z");
}

</style>
