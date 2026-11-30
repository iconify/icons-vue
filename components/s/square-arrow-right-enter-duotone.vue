<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/so7639bqv.css';
import '../../css/o/o8scmcc3i.css';
import '../../css/g/g7rj_-84t.css';
import '../../css/u/usqm9xb-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="so7639bqv"/><path class="o8scmcc3i"/><path class="g7rj_-84t"/><path class="usqm9xb-g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-right-enter-duotone" /></template>
