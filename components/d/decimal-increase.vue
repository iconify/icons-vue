<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/itx3qnt6r.css';
import '../../css/v/vsz0y9bfc.css';
import '../../css/d/dg5doyb_s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="itx3qnt6r"/><path class="vsz0y9bfc"/><line x1="7" x2="19.5" y1="17.5" y2="17.5"/><path class="dg5doyb_s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:decimal-increase" /></template>
