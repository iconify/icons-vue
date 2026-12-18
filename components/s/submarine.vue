<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/fg8h0en6d.css';
import '../../css/m/msnw7b9uc.css';
import '../../css/h/hs6gmbb6o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fg8h0en6d"/><path class="msnw7b9uc"/><path class="hs6gmbb6o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:submarine" /></template>
