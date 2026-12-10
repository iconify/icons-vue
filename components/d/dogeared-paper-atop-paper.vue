<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d_238-bgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="d_238-bgm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dogeared-paper-atop-paper" /></template>
