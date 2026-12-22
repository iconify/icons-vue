<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f0zjd5b9y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-currency-euro-fill-sharp" /></template>
<style>
.f0zjd5b9y {
  fill: currentColor;
  d: path("M13 2c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v12a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1Zm0 7h5l-5-5Zm-3.697 5H9a1 1 0 0 0 0 2h.303a3.832 3.832 0 0 0 6.404 1.707a.999.999 0 1 0-1.414-1.414A1.828 1.828 0 0 1 11.468 16H12a1 1 0 0 0 0-2h-.532a1.832 1.832 0 0 1 2.825-.293a.999.999 0 1 0 1.414-1.414A3.82 3.82 0 0 0 13 11.172A3.83 3.83 0 0 0 9.303 14");
}

</style>
