<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kd28j-6ax.css';
import '../../css/q/qhlcopead.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kd28j-6ax"/><rect class="qhlcopead"/><line x1="10.75" x2="13.25" y1="11.75" y2="11.75"/><line x1="12" x2="12" y1="14.75" y2="21"/><line x1="9" x2="15" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:parking-meter" /></template>
