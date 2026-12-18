<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/riw66n7ac.css';
import '../../css/g/gk7witbhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="riw66n7ac"/><line x1="7" x2="10.5" y1="11.5" y2="15"/><line x1="10.5" x2="7" y1="11.5" y2="15"/><path class="gk7witbhk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:remote-wipe" /></template>
