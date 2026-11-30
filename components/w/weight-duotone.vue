<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cg23_2b5x.css';
import '../../css/w/weqndxbwb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cg23_2b5x"/><path class="weqndxbwb"/><path class="cg23_2b5x"/><path class="weqndxbwb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:weight-duotone" /></template>
