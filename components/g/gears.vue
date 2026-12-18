<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ioz5ohwaj.css';
import '../../css/f/f6vzlwb3m.css';
import '../../css/b/buj3hz-6e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ioz5ohwaj"/><circle class="f6vzlwb3m"/><circle class="buj3hz-6e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gears" /></template>
