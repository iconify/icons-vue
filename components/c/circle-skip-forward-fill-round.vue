<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v6d8c2xyn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-skip-forward-fill-round" /></template>
<style>
.v6d8c2xyn {
  fill: currentColor;
  d: path("M2.786 8.107C4.936 3.02 10.804.639 15.892 2.788s7.469 8.016 5.32 13.104s-8.016 7.469-13.104 5.32S.637 13.195 2.786 8.107m8.794 1.006A2.5 2.5 0 0 0 7 10.5v3a2.5 2.5 0 0 0 4.58 1.387l1-1.5a2.5 2.5 0 0 0 0-2.774ZM17 15V9a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0");
}

</style>
