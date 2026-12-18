<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ik2lobbsh.css';
import '../../css/d/des_ht_ml.css';
import '../../css/w/w6c2sfbdm.css';
import '../../css/k/k5cuun4bu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ik2lobbsh"/><path class="des_ht_ml"/><path class="w6c2sfbdm"/><circle class="k5cuun4bu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:atom" /></template>
