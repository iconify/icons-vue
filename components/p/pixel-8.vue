<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/arielbc4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="arielbc4z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-8" /></template>
