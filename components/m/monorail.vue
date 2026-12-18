<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l5s63ozmz.css';
import '../../css/r/r1nb6bb6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l5s63ozmz"/><line x1="3" x2="20.9" y1="9" y2="9"/><line x1="2.75" x2="21.25" y1="16.5" y2="16.5"/><line x1="7" x2="7" y1="13.5" y2="16.5"/><line x1="17" x2="17" y1="13.5" y2="16.5"/><path class="r1nb6bb6y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:monorail" /></template>
