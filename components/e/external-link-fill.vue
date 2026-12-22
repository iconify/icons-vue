<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ewi6m4xqz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:external-link-fill" /></template>
<style>
.ewi6m4xqz {
  fill: currentColor;
  d: path("m15.914 9.5l-2.207 2.207a.999.999 0 1 1-1.414-1.414L17.586 5H15a1 1 0 0 1 0-2h5a1 1 0 0 1 1 1v5a1 1 0 0 1-2 0V6.414Zm-2.828-2.829l-2.207 2.208a3 3 0 0 0 0 4.242a3 3 0 0 0 4.242 0l2.208-2.207l2.378 2.379A1 1 0 0 1 20 14v3a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3V7a3 3 0 0 1 3-3h3c.265 0 .52.105.707.293Z");
}

</style>
