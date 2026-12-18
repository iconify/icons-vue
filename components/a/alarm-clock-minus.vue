<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v8sg_tuwg.css';
import '../../css/d/dan62-49z.css';
import '../../css/f/fqg-d6bob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v8sg_tuwg"/><path class="dan62-49z"/><line x1="7.25" x2="5.75" y1="18.75" y2="20.5"/><path class="fqg-d6bob"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:alarm-clock-minus" /></template>
