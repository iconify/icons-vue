<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mz52isg5o.css';
import '../../css/w/wbkrq8luj.css';
import '../../css/i/ijejc5g-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mz52isg5o"/><path class="wbkrq8luj wm-a"/><path class="ijejc5g-y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:trumpet-duo" /></template>
