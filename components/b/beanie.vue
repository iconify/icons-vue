<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ke_c3-7vt.css';
import '../../css/t/t88z8mbby.css';
import '../../css/o/oqfz-dbhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ke_c3-7vt"/><circle class="t88z8mbby"/><rect class="oqfz-dbhk"/><line x1="8" x2="8" y1="17" y2="18"/><line x1="12" x2="12" y1="17" y2="18"/><line x1="16" x2="16" y1="17" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:beanie" /></template>
