<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kflnevbov.css';
import '../../css/q/q2n6shbbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kflnevbov"/><line x1="3" x2="21" y1="21" y2="21"/><line x1="5" x2="19" y1="7" y2="7"/><rect class="q2n6shbbd"/><line x1="12" x2="12" y1="10" y2="18"/><line x1="8" x2="16" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-booth" /></template>
