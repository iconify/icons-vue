<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cqstv9b5d.css';
import '../../css/o/on87yvvoq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="cqstv9b5d"/><path class="on87yvvoq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:riscv-wordmark" /></template>
