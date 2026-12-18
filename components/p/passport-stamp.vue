<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n5jpltwdt.css';
import '../../css/u/uts61l3nc.css';
import '../../css/s/si4hlkocs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n5jpltwdt"/><line x1="7.25" x2="13.75" y1="7" y2="7"/><line x1="7.25" x2="11.25" y1="10.5" y2="10.5"/><circle class="uts61l3nc"/><path class="si4hlkocs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:passport-stamp" /></template>
