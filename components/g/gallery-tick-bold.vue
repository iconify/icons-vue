<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jaz2nd6mj.css';
import '../../css/b/beene2b4z.css';
import '../../css/j/jhh2bzxrz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jaz2nd6mj"/><path class="beene2b4z"/><path class="jhh2bzxrz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-tick-bold" /></template>
