<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dae7x2ufe.css';
import '../../css/v/vi_4l5bfi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="dae7x2ufe"/><path class="vi_4l5bfi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:cubase-wordmark" /></template>
