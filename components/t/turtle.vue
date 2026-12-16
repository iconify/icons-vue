<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o3iykjc_u.css';
import '../../css/m/mgaqdfb0c.css';
import '../../css/u/uxfkzyb4u.css';
import '../../css/y/y-8fse6kr.css';
import '../../css/j/jefnl2zyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o3iykjc_u wm-k"/><path class="mgaqdfb0c"/><path class="uxfkzyb4u wm-k"/><circle class="y-8fse6kr"/><path class="jefnl2zyl wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:turtle" /></template>
