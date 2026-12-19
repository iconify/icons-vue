<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/lv6cdvbnp.css';
import '../../css/i/id36ogb9g.css';
import '../../css/i/i7r3nlbwg.css';
import '../../css/g/gz_am7bvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lv6cdvbnp"/><path class="id36ogb9g"/><path class="i7r3nlbwg"/><path class="gz_am7bvq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:plug-bold" /></template>
