<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in1dviszv.css';
import '../../css/j/jy340_b8w.css';
import '../../css/t/trxxz0bto.css';
import '../../css/p/pdb40fbeb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="jy340_b8w"/><path class="trxxz0bto"/><path class="pdb40fbeb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-twotone" /></template>
