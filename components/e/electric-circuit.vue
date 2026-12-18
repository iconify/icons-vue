<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h1_wgjbel.css';
import '../../css/d/dilyx4bal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h1_wgjbel"/><circle class="dilyx4bal"/><line x1="10.6" x2="13.4" y1="4.1" y2="6.9"/><line x1="13.4" x2="10.6" y1="4.1" y2="6.9"/><line x1="10" x2="10" y1="16.75" y2="21.25"/><line x1="13.5" x2="13.5" y1="17.75" y2="20.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:electric-circuit" /></template>
