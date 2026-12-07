<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cxk9fgbrd.css';
import '../../css/s/s0x_det9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="cxk9fgbrd"/><path clip-rule="evenodd" class="s0x_det9s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:tortoise-16" /></template>
