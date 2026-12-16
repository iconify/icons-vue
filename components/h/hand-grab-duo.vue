<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iwdbxi49z.css';
import '../../css/e/e4fdphdph.css';
import '../../css/t/t43p0ehnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iwdbxi49z wm-k"/><path class="e4fdphdph wm-k"/><path class="t43p0ehnk wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-grab-duo" /></template>
