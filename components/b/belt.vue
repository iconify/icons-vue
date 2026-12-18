<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f85g5ccgp.css';
import '../../css/x/x01twl7gd.css';
import '../../css/f/f19t7-6vf.css';
import '../../css/z/zcwz-nomc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f85g5ccgp"/><rect class="x01twl7gd"/><line x1="9" x2="14" y1="12" y2="12"/><circle class="f19t7-6vf"/><circle class="zcwz-nomc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:belt" /></template>
