<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5vgbcb_s.css';
import '../../css/r/rfq28m8wg.css';
import '../../css/l/lju2xjr2g.css';
import '../../css/c/c9fnpsbop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="rfq28m8wg"/><path class="lju2xjr2g"/><path class="c9fnpsbop"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cl-4x3" /></template>
