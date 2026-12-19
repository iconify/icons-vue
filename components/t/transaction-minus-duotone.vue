<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/a/akf-8bbra.css';
import '../../css/x/xcqpoz7xg.css';
import '../../css/x/x-mlfhr9b.css';
import '../../css/m/mo1s1pblp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="akf-8bbra"/><path class="xcqpoz7xg"/></g><path class="x-mlfhr9b"/><path class="mo1s1pblp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:transaction-minus-duotone" /></template>
