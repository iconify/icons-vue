<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/onleaxfnv.css';
import '../../css/o/o5v_7f8kz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="onleaxfnv"/><circle class="o5v_7f8kz"/><line x1="14.5" x2="14.5" y1="6" y2="11.5"/><line x1="18" x2="18" y1="8.5" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hand-ok" /></template>
