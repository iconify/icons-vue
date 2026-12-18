<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xue0c2b3t.css';
import '../../css/k/knkuhacur.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xue0c2b3t"/><path class="knkuhacur"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:trophy-duo-stroke" /></template>
