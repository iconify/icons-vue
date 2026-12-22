<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jkd9b_buq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shadow-fill-sharp" /></template>
<style>
.jkd9b_buq {
  fill: currentColor;
  d: path("M2.786 8.107C4.936 3.02 10.804.639 15.892 2.788s7.469 8.016 5.32 13.104s-8.016 7.469-13.104 5.32S.637 13.195 2.786 8.107M12.01 5H12a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2M12 10h6a1 1 0 0 0 0-2h-6a1 1 0 0 0 0 2m7 1h-7a1 1 0 0 0 0 2h7a1 1 0 0 0 0-2m-7 5h6a1 1 0 0 0 0-2h-6a1 1 0 0 0 0 2m0 3h.01a1 1 0 0 0 0-2H12a1 1 0 0 0 0 2");
}

</style>
