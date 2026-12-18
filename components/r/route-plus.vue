<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/btua857bl.css';
import '../../css/g/g38jmdb2i.css';
import '../../css/c/cyajbjb6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="btua857bl"/><circle class="g38jmdb2i"/><path class="cyajbjb6g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:route-plus" /></template>
