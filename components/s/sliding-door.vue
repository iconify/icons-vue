<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bhgkr2q1e.css';
import '../../css/l/lgdgcxb8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bhgkr2q1e"/><line x1="2.75" x2="21.25" y1="21" y2="21"/><line x1="12" x2="12" y1="3" y2="21"/><path class="lgdgcxb8h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sliding-door" /></template>
