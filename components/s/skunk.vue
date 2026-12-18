<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/igbu0_glu.css';
import '../../css/u/ungw48i5h.css';
import '../../css/i/i7f0c9eyb.css';
import '../../css/b/bgpihdcen.css';
import '../../css/y/yu9il7bdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="igbu0_glu"/><path class="ungw48i5h"/><circle class="i7f0c9eyb"/><circle class="bgpihdcen"/><circle class="yu9il7bdq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:skunk" /></template>
