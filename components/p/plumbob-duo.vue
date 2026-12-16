<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/czvnkhjpg.css';
import '../../css/e/ep57owtiq.css';
import '../../css/d/dg2gcmbun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="czvnkhjpg wm-k"/><path class="ep57owtiq wm-k"/><path class="dg2gcmbun wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:plumbob-duo" /></template>
