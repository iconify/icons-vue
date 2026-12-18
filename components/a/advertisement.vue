<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f7ptb2bpo.css';
import '../../css/f/f5rqupb7l.css';
import '../../css/u/ud6lkebdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f7ptb2bpo"/><path class="f5rqupb7l"/><line x1="6.73" x2="10.27" y1="11.25" y2="11.25"/><path class="ud6lkebdf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:advertisement" /></template>
