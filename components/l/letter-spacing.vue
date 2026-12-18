<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mu-aqub_w.css';
import '../../css/y/yp63i0b8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mu-aqub_w"/><line x1="9" x2="15" y1="11.5" y2="11.5"/><line x1="3.5" x2="20.5" y1="19" y2="19"/><path class="yp63i0b8y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:letter-spacing" /></template>
