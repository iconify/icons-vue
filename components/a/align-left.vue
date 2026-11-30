<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t_l-p1bke.css';
import '../../css/u/ug3z9lush.css';
import '../../css/e/etjt6ibho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t_l-p1bke"/><path class="ug3z9lush"/><path class="etjt6ibho"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-left" /></template>
