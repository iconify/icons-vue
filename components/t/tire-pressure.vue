<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tckzh4bqi.css';
import '../../css/n/nmdbwgbnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tckzh4bqi"/><line x1="8.5" x2="8.5" y1="19" y2="21"/><line x1="12" x2="12" y1="19" y2="21"/><line x1="15.5" x2="15.5" y1="19" y2="21"/><line x1="12" x2="12" y1="7.5" y2="12.5"/><circle class="nmdbwgbnz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tire-pressure" /></template>
