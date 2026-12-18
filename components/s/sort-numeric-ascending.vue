<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g2mt9y20r.css';
import '../../css/u/uag73mbvp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="6.5" y1="20" y2="4"/><path class="g2mt9y20r"/><line x1="15.5" x2="19.5" y1="10" y2="10"/><circle class="uag73mbvp"/><line x1="18.69" x2="16.25" y1="17.74" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sort-numeric-ascending" /></template>
