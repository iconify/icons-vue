<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqe9s_ntf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="wqe9s_ntf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-unicycle" /></template>
