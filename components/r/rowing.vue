<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f7mc3ddll.css';
import '../../css/d/dycxdqobe.css';
import '../../css/l/lf2r26fwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f7mc3ddll"/><circle class="dycxdqobe"/><path class="lf2r26fwc"/><line x1="15.25" x2="18.75" y1="9.5" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rowing" /></template>
