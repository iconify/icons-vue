<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/ra06ugb2w.css';
import '../../css/r/roppwn1ta.css';
import '../../css/q/q7b317bvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ra06ugb2w"/><line x1="8.25" x2="20.5" y1="12" y2="12"/><path class="roppwn1ta"/><path class="q7b317bvw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:load-balancer" /></template>
