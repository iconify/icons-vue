<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iz2da2z4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="iz2da2z4b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:surprised-face-in-circle" /></template>
