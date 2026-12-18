<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e9m9ivbwo.css';
import '../../css/f/f9uc6zb5i.css';
import '../../css/q/q1dqm5g6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e9m9ivbwo"/><line x1="4.5" x2="19.5" y1="12" y2="12"/><path class="f9uc6zb5i"/><circle class="q1dqm5g6j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sundae" /></template>
