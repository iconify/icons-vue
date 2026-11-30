<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gv5hwowpm.css';
import '../../css/p/pbku1cbmf.css';
import '../../css/w/wxnni2bny.css';
import '../../css/s/sw04oac7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gv5hwowpm"/><path class="pbku1cbmf"/><path class="wxnni2bny"/><path class="sw04oac7x"/><path class="pbku1cbmf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pill-bottle-duotone" /></template>
