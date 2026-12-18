<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/omt0anyvk.css';
import '../../css/d/dzafhn8xw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="omt0anyvk"/><path class="dzafhn8xw"/><line x1="17" x2="17" y1="3" y2="5"/><line x1="19" x2="20.5" y1="5.5" y2="4"/><line x1="19.5" x2="21.25" y1="7.75" y2="7.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gold-bar" /></template>
