<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mja955j-z.css';
import '../../css/b/b06x60i_s.css';
import '../../css/l/ltjyy7--l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mja955j-z"/><path class="b06x60i_s"/><path class="ltjyy7--l"/><path class="mja955j-z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:phone-call-duotone" /></template>
