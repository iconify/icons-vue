<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e-3joab7g.css';
import '../../css/d/dv_f1sbdm.css';
import '../../css/q/q1plfr7-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="e-3joab7g wm-k"/><path class="dv_f1sbdm wm-a"/><path class="q1plfr7-b wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:toaster" /></template>
