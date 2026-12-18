<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v-2iygbgq.css';
import '../../css/g/gcmpfpb3s.css';
import '../../css/v/v9ujpzbis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="v-2iygbgq"/><circle class="gcmpfpb3s"/><path class="v9ujpzbis"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:parent-child" /></template>
