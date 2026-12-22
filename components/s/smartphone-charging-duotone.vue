<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/e/ekgo0ibnj.css';
import '../../css/t/t_j-e8bln.css';
import '../../css/f/fsgh9ubnr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ekgo0ibnj"/><path class="t_j-e8bln"/><path class="fsgh9ubnr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:smartphone-charging-duotone" /></template>
