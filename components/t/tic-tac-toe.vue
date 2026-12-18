<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xy2g4bc3w.css';
import '../../css/n/n5jerv7mv.css';
import '../../css/b/b162apb4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xy2g4bc3w"/><circle class="n5jerv7mv"/><path class="b162apb4x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tic-tac-toe" /></template>
