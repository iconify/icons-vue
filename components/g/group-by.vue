<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/igqnwnjlq.css';
import '../../css/k/kabuolbiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="igqnwnjlq"/><line x1="9" x2="20.5" y1="5" y2="5"/><line x1="9" x2="16" y1="8.5" y2="8.5"/><path class="kabuolbiw"/><line x1="9" x2="20.5" y1="15.5" y2="15.5"/><line x1="9" x2="16" y1="19" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:group-by" /></template>
