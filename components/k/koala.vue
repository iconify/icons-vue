<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i0mdj0lrg.css';
import '../../css/p/p1g75vb7i.css';
import '../../css/p/p58jc71wr.css';
import '../../css/i/i7f0c9eyb.css';
import '../../css/b/bgpihdcen.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="i0mdj0lrg"/><path class="p1g75vb7i"/><rect class="p58jc71wr"/><circle class="i7f0c9eyb"/><circle class="bgpihdcen"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:koala" /></template>
