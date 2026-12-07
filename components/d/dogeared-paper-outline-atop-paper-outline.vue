<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yk396wbsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="yk396wbsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dogeared-paper-outline-atop-paper-outline" /></template>
