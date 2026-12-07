<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ik-zfm8vs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ik-zfm8vs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-9" /></template>
