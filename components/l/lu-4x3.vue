<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lyroak62h.css';
import '../../css/d/dwdj3_b_r.css';
import '../../css/z/z8ps-b1jm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="lyroak62h"/><path class="dwdj3_b_r"/><path class="z8ps-b1jm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:lu-4x3" /></template>
