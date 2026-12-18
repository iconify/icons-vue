<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zzbkn3b3r.css';
import '../../css/w/w-rip4ezp.css';
import '../../css/g/glno5y8bn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zzbkn3b3r"/><circle class="w-rip4ezp"/><path class="glno5y8bn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:turtle" /></template>
