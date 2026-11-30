<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g1--v04yk.css';
import '../../css/h/h8c5cjbyi.css';
import '../../css/k/kmmd66rbx.css';
import '../../css/a/ax5s5hb4q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g1--v04yk"/><path class="h8c5cjbyi"/><path class="kmmd66rbx"/><path class="ax5s5hb4q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:volume-off-filled" /></template>
