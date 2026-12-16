<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fgb-j-doz.css';
import '../../css/c/c7lfy3bmf.css';
import '../../css/f/fqwcbhb-i.css';
import '../../css/w/w6pcq3b-n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fgb-j-doz"/><path class="c7lfy3bmf wm-a"/><path class="fqwcbhb-i"/><path class="w6pcq3b-n wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-down-up-duo" /></template>
