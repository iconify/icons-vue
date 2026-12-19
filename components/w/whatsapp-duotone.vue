<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/x/xa0bn8kbr.css';
import '../../css/h/hu-mzob5s.css';
import '../../css/m/moe8hpb9c.css';
import '../../css/o/o4mwakano.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="xa0bn8kbr"/><path class="hu-mzob5s"/></g><path class="moe8hpb9c"/><path class="o4mwakano"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:whatsapp-duotone" /></template>
