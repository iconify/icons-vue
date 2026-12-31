<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ht6sgct4i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-edit-corner-fill" /></template>
<style>
.ht6sgct4i {
  fill: currentColor;
  d: path("m3.382 7l.724-1.447C4.649 4.469 5.658 3.001 7 3h10c1.341.001 2.351 1.468 2.894 2.552L20.618 7ZM11 18v2a1 1 0 0 1-1 1H6a3 3 0 0 1-3-3V9h18v1.529a1 1 0 0 1-1.499.867a3.01 3.01 0 0 0-3.626.479l-4 4A3 3 0 0 0 11 18m2 3v-3c0-.265.105-.52.293-.707L16.586 14a2 2 0 0 1 2.828 0L21 15.586a2 2 0 0 1 0 2.828l-3.293 3.293A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1");
}

</style>
