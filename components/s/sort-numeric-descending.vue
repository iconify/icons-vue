<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g-ui_lbqu.css';
import '../../css/k/kjz9pc1cs.css';
import '../../css/u/unebchb7a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="6.5" y1="4" y2="20"/><path class="g-ui_lbqu"/><circle class="kjz9pc1cs"/><line x1="18.69" x2="16.25" y1="7.24" y2="10"/><path class="unebchb7a"/><line x1="15.5" x2="19.5" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sort-numeric-descending" /></template>
