<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ntfgq2bsf.css';
import '../../css/u/uzq7kdb7b.css';
import '../../css/p/p-lkpebqt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ntfgq2bsf"/><circle class="uzq7kdb7b"/><path class="p-lkpebqt"/><line x1="4" x2="20" y1="5" y2="5"/><line x1="4" x2="15" y1="9" y2="9"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:read-mode" /></template>
