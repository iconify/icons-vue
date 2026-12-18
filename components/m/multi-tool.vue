<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v2zrlt31d.css';
import '../../css/p/pycwafbxz.css';
import '../../css/v/vchjptkob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v2zrlt31d"/><circle class="pycwafbxz"/><path class="vchjptkob"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:multi-tool" /></template>
