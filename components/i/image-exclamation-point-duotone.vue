<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/g/gxp8_jc5b.css';
import '../../css/h/hu78kul4p.css';
import '../../css/f/fe81k0bsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gxp8_jc5b"/><path class="hu78kul4p"/><path class="fe81k0bsy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:image-exclamation-point-duotone" /></template>
