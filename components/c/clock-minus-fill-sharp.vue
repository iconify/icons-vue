<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sk2m9rb1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clock-minus-fill-sharp" /></template>
<style>
.sk2m9rb1k {
  fill: currentColor;
  d: path("M18.749 14H15a3 3 0 0 0-2.611 4.488c.17.299.175.666.012.969a1 1 0 0 1-.816.524A8.999 8.999 0 0 1 5.258 4.07a9 9 0 0 1 10.564-.669a9.005 9.005 0 0 1 3.895 9.848a1 1 0 0 1-.968.751M12 7a1 1 0 0 0-2 0v4a1 1 0 0 0 1 1h3a1 1 0 0 0 0-2h-2Zm9 9a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Z");
}

</style>
