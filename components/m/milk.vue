<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b6pz7giey.css';
import '../../css/s/sf_wg5b9a.css';
import '../../css/f/f8b5r6bmf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b6pz7giey"/><rect class="sf_wg5b9a"/><line x1="6.5" x2="17.5" y1="9.5" y2="9.5"/><path class="f8b5r6bmf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:milk" /></template>
