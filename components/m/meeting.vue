<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mdd9rz7mo.css';
import '../../css/u/u33t53fay.css';
import '../../css/k/k2s72ewnm.css';
import '../../css/o/oyabwlbtb.css';
import '../../css/g/g7zg0tsjs.css';
import '../../css/s/swn2---gv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="mdd9rz7mo"/><path class="u33t53fay"/><circle class="k2s72ewnm"/><path class="oyabwlbtb"/><circle class="g7zg0tsjs"/><path class="swn2---gv"/><line x1="2.75" x2="21.25" y1="15.25" y2="15.25"/><line x1="5.5" x2="5.5" y1="15.25" y2="20.5"/><line x1="18.5" x2="18.5" y1="15.25" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:meeting" /></template>
