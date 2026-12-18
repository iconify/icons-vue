<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rusghr2cp.css';
import '../../css/p/p4fn83b_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="rusghr2cp"/><path class="p4fn83b_v"/><line x1="13" x2="21.25" y1="14" y2="14"/><line x1="20" x2="20" y1="14" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pole-vault" /></template>
