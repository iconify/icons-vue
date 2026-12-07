<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ey03h985l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ey03h985l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pen-nib-bottom-right" /></template>
