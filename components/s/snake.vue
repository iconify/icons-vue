<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v2veef3mu.css';
import '../../css/q/q9bni3njm.css';
import '../../css/h/hq3dsjfnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="v2veef3mu"/><circle class="q9bni3njm"/><path class="hq3dsjfnl wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:snake" /></template>
