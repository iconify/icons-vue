<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dbna4rb4h.css';
import '../../css/a/azpvbcbbw.css';
import '../../css/o/o7kmxyb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dbna4rb4h"/><line x1="3" x2="21" y1="8" y2="8"/><line x1="8.5" x2="8.5" y1="8" y2="21"/><line x1="3" x2="10" y1="13.5" y2="13.5"/><circle class="azpvbcbbw"/><path class="o7kmxyb0v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:timetable" /></template>
