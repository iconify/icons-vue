<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mu460-dgv.css';
import '../../css/o/oqj7czs9o.css';
import '../../css/m/m3bw9tbaa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mu460-dgv"/><path class="oqj7czs9o wm-a"/><path class="m3bw9tbaa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:french-fries-duo" /></template>
