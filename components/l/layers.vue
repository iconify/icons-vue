<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgqnbny2u.css';
import '../../css/o/oud4hipiw.css';
import '../../css/b/bgfculk0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jgqnbny2u"/><path class="oud4hipiw"/><path class="bgfculk0x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:layers" /></template>
