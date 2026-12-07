<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f3pu3wmmk.css';
import '../../css/v/v4t3l6h1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="f3pu3wmmk"/><path clip-rule="evenodd" class="v4t3l6h1j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:ui-panel-left-collapse-16" /></template>
