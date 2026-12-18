<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fxwnb7vgp.css';
import '../../css/b/bopi9b9jn.css';
import '../../css/c/cijjbmato.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="fxwnb7vgp"/><circle class="bopi9b9jn"/><path class="cijjbmato"/><line x1="6.41" x2="10.25" y1="17.59" y2="13.75"/><line x1="13.75" x2="17.59" y1="10.25" y2="6.41"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:waypoint" /></template>
