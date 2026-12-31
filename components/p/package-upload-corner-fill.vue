<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s5vf__fod"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-upload-corner-fill" /></template>
<style>
.s5vf__fod {
  fill: currentColor;
  d: path("M20.618 7H3.382l.724-1.447C4.649 4.469 5.658 3.001 7 3h10c1.341.001 2.351 1.468 2.894 2.552Zm-2.6 5h-.03a3 3 0 0 0-2.113.875l-3 3a3.01 3.01 0 0 0-.479 3.626A1 1 0 0 1 11.529 21H6a3 3 0 0 1-3-3V9h18v2.529a1 1 0 0 1-1.499.867A2.9 2.9 0 0 0 18.018 12m2.275 6.707L19 17.414V21a1 1 0 0 1-2 0v-3.586l-1.293 1.293a.999.999 0 1 1-1.414-1.414l3-3a1 1 0 0 1 1.414 0l3 3a.999.999 0 1 1-1.414 1.414");
}

</style>
