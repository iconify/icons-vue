<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rbf51t9dj.css';
import '../../css/a/ai7q5m0yy.css';
import '../../css/d/deerzsbja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rbf51t9dj"/><path class="ai7q5m0yy"/><path class="deerzsbja"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-down-to-dot" /></template>
