<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ks6jkbbsx.css';
import '../../css/m/m9_v9tfin.css';
import '../../css/i/iiouxzb9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ks6jkbbsx"/><circle class="m9_v9tfin"/><line x1="9.75" x2="21" y1="12" y2="12"/><line x1="11.75" x2="11.75" y1="10" y2="14"/><path class="iiouxzb9t"/><line x1="15.5" x2="15.5" y1="12" y2="14.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:master-key" /></template>
