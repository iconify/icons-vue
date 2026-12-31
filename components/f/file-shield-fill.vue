<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h2u8hu_zl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-shield-fill" /></template>
<style>
.h2u8hu_zl {
  fill: currentColor;
  d: path("M19.707 8.293A1 1 0 0 1 20 9v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293ZM13 7a2 2 0 0 0 2 2h3l-5-5Zm-.293 5.293a1 1 0 0 0-1.414 0c-.336.335-.792.707-1.293.707c-.531 0-1.039.21-1.414.586A2 2 0 0 0 8 15c0 1.087.283 2.142.969 3c.676.844 1.629 1.417 2.584 1.894a1 1 0 0 0 .894 0C14.546 18.845 15.999 17.581 16 15c0-.531-.21-1.039-.586-1.414A2 2 0 0 0 14 13c-.501 0-.957-.372-1.293-.707");
}

</style>
