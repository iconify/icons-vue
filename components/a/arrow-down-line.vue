<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/audkxyycj.css';
import '../../css/m/mkdhgjzem.css';
import '../../css/o/oj9x4eb5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="audkxyycj"/><path class="mkdhgjzem"/><path class="oj9x4eb5z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-down-line" /></template>
