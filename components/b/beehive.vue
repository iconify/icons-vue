<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/ws05v0aiq.css';
import '../../css/d/d8l34wbkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ws05v0aiq"/><line x1="6.63" x2="17.37" y1="9.75" y2="9.75"/><line x1="5.07" x2="18.93" y1="13.25" y2="13.25"/><line x1="4.27" x2="19.73" y1="16.75" y2="16.75"/><path class="d8l34wbkm"/><line x1="12" x2="12" y1="6" y2="3.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:beehive" /></template>
