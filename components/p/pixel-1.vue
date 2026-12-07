<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ekh2wev8p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ekh2wev8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-1" /></template>
