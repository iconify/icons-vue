<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ik7apfbmt.css';
import '../../css/f/f_0itxfwx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ik7apfbmt"/><line x1="6.7" x2="4.25" y1="6.7" y2="4.25"/><line x1="17.3" x2="19.75" y1="17.3" y2="19.75"/><path class="f_0itxfwx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:muscle" /></template>
