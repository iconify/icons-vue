<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y8m2fyrdd.css';
import '../../css/e/ecxxo23sq.css';
import '../../css/c/cbgvxvexr.css';
import '../../css/d/djan6pbam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="y8m2fyrdd"/><path class="ecxxo23sq"/><path class="cbgvxvexr"/><path class="djan6pbam"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wifi-low" /></template>
