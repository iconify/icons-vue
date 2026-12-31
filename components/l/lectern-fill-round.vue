<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kznw1ajyq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lectern-fill-round" /></template>
<style>
.kznw1ajyq {
  fill: currentColor;
  d: path("m13.932 4.518l2.189 2.189A3 3 0 0 1 17 8.828V10h2a2.235 2.235 0 0 1 2 3.236l-.382.764H3.382L3 13.236A2.234 2.234 0 0 1 5 10h10V8.828a1 1 0 0 0-.293-.707l-2.189-2.189a2 2 0 1 1 1.414-1.414M16 20h2a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2h2v-4h8Z");
}

</style>
