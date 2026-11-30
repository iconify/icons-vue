<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n7dno0bmk.css';
import '../../css/l/l-usy9b3i.css';
import '../../css/l/lurjcz9uc.css';
import '../../css/c/ce8hefgru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n7dno0bmk"/><path class="l-usy9b3i"/><path class="lurjcz9uc"/><path class="ce8hefgru"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-up-duotone" /></template>
