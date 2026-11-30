<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n6fizubqr.css';
import '../../css/u/uzga3ib4v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n6fizubqr"/><path class="uzga3ib4v"/><path class="n6fizubqr"/><path class="uzga3ib4v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fast-forward-duotone" /></template>
