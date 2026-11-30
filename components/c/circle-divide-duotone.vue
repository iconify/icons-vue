<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n1xnc4fyw.css';
import '../../css/f/fm3jhdoaf.css';
import '../../css/o/oxr82chux.css';
import '../../css/o/ogt60mbts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n1xnc4fyw"/><path class="n1xnc4fyw"/><path class="fm3jhdoaf"/><path class="oxr82chux"/><path class="ogt60mbts"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circle-divide-duotone" /></template>
