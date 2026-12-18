<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kunwm-y6d.css';
import '../../css/g/gjqwdob4h.css';
import '../../css/o/ogor7vb_q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kunwm-y6d"/><path class="gjqwdob4h"/><path class="ogor7vb_q"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:store-off" /></template>
