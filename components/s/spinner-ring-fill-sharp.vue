<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yo-rj2bca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:spinner-ring-fill-sharp" /></template>
<style>
.yo-rj2bca {
  fill: currentColor;
  d: path("M12 2c5.523 0 10 4.477 10 10a1 1 0 0 1-2 0a7.9 7.9 0 0 0-.609-3.061A8 8 0 0 0 12 4a1 1 0 0 1 0-2m8.91 14.54A10 10 0 1 1 7.46 3.09a1 1 0 1 1 .908 1.782A7.9 7.9 0 0 0 5.999 6.71A8 8 0 0 0 17.29 18.001a7.9 7.9 0 0 0 1.838-2.369a1 1 0 0 1 1.782.908");
}

</style>
