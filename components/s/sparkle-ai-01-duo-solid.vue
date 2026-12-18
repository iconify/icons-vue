<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/l/l49xpyboi.css';
import '../../css/c/cp9xwlb0z.css';
import '../../css/o/oc1yg9btx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="l49xpyboi"/><path class="cp9xwlb0z"/></g><path class="oc1yg9btx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sparkle-ai-01-duo-solid" /></template>
