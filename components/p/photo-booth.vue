<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ky4v2ibuk.css';
import '../../css/c/cswgn7air.css';
import '../../css/c/casohmb1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ky4v2ibuk"/><line x1="3" x2="21" y1="21" y2="21"/><line x1="4.5" x2="19.5" y1="8" y2="8"/><path class="cswgn7air"/><circle class="casohmb1r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:photo-booth" /></template>
