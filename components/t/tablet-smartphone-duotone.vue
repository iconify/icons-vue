<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/z/zurffob_y.css';
import '../../css/i/inw4cjbbm.css';
import '../../css/d/da_zv7gol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zurffob_y"/><path class="inw4cjbbm"/><path class="da_zv7gol"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:tablet-smartphone-duotone" /></template>
