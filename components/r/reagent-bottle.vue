<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gikd_zb_s.css';
import '../../css/q/q-4yfkbqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gikd_zb_s"/><line x1="9" x2="15" y1="6" y2="6"/><rect class="q-4yfkbqb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:reagent-bottle" /></template>
