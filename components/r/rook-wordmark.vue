<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/acczxgbzk.css';
import '../../css/x/xl-s5zbbt.css';
import '../../css/r/rrcr4qbsm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="acczxgbzk"/><path class="xl-s5zbbt"/><path class="rrcr4qbsm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:rook-wordmark" /></template>
