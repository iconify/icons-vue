<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_9fv4bkv.css';
import '../../css/r/rda7zfqdc.css';
import '../../css/n/nbxv73-5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h_9fv4bkv"/><line x1="17.25" x2="20.25" y1="5.5" y2="5.5"/><line x1="18.25" x2="18.75" y1="10" y2="18.5"/><circle class="rda7zfqdc"/><circle class="nbxv73-5j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:moped" /></template>
