<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/le5vwu19b.css';
import '../../css/a/abdph3bwc.css';
import '../../css/m/mja955j-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="le5vwu19b"/><path class="abdph3bwc"/><path class="mja955j-z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:phone-outgoing" /></template>
