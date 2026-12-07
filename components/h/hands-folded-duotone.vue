<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/l39lgebrn.css';
import '../../css/x/xrh1mjbdp.css';
import '../../css/i/ivhp04s8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="l39lgebrn"/><path class="xrh1mjbdp"/><path class="ivhp04s8x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:hands-folded-duotone" /></template>
