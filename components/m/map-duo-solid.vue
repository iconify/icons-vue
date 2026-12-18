<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/j/jtf1yobjd.css';
import '../../css/w/w6gs9-55b.css';
import '../../css/p/pir-yvfjg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="jtf1yobjd"/><path class="w6gs9-55b"/></g><path clip-rule="evenodd" class="pir-yvfjg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map-duo-solid" /></template>
