<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tyefmdbgl.css';
import '../../css/m/mupbi1png.css';
import '../../css/t/tppqcnb5n.css';
import '../../css/g/gmx7oq6qe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tyefmdbgl"/><path class="mupbi1png"/><path class="tppqcnb5n"/><path class="gmx7oq6qe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sticky-note" /></template>
