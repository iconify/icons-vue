<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/m/mc-7ysbvl.css';
import '../../css/v/vu_c35_pv.css';
import '../../css/d/dxvkw6bxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mc-7ysbvl"/><path class="vu_c35_pv"/><path class="dxvkw6bxv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:mouse-pointer-duotone" /></template>
