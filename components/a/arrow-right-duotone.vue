<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qw6e6ib0y.css';
import '../../css/m/mo0zoenwe.css';
import '../../css/u/u6ihbtsvt.css';
import '../../css/b/bh4ej1bsv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qw6e6ib0y"/><path class="mo0zoenwe"/><path class="u6ihbtsvt"/><path class="bh4ej1bsv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-right-duotone" /></template>
