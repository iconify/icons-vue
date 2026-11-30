<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gd7_aoexf.css';
import '../../css/j/ji96y7sxn.css';
import '../../css/j/jhqy64-ot.css';
import '../../css/w/w-pebbcox.css';
import '../../css/g/gmmc35f2l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gd7_aoexf"/><path class="ji96y7sxn"/><path class="jhqy64-ot"/><path class="w-pebbcox"/><path class="gmmc35f2l"/><path class="ji96y7sxn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mail-badge-duotone" /></template>
