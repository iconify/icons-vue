<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/t/t_j-e8bln.css';
import '../../css/f/fsgh9ubnr.css';
import '../../css/w/wtvptr35v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="t_j-e8bln"/><path class="fsgh9ubnr"/><path class="wtvptr35v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:smartphone-duotone" /></template>
