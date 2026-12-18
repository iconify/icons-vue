<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fz9um3bxz.css';
import '../../css/l/l-hq0_l7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fz9um3bxz"/><line x1="12" x2="12" y1="6.5" y2="20.5"/><path class="l-hq0_l7f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:documentation" /></template>
