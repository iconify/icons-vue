<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/idednqb6t.css';
import '../../css/i/icw-7fb0t.css';
import '../../css/f/f5cxgmh2f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="idednqb6t"/><circle class="icw-7fb0t"/><circle class="f5cxgmh2f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tool-chest" /></template>
