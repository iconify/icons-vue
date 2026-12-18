<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m5s8hybed.css';
import '../../css/j/jvhinybnf.css';
import '../../css/y/y4u-o7bze.css';
import '../../css/l/lpixl1otf.css';
import '../../css/u/u-h1a0bzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m5s8hybed"/><path class="jvhinybnf"/><circle class="y4u-o7bze"/><circle class="lpixl1otf"/><circle class="u-h1a0bzr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pizza" /></template>
