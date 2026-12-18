<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xl51ymo_c.css';
import '../../css/a/a1wdeabgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xl51ymo_c"/><path class="a1wdeabgm"/><line x1="15" x2="15" y1="12" y2="19"/><line x1="12" x2="18" y1="6.75" y2="10.25"/><line x1="3" x2="6" y1="8.5" y2="8.5"/><line x1="4" x2="6" y1="12" y2="12"/><line x1="3" x2="6" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:express-delivery" /></template>
