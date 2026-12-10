<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zrzqfnlgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="zrzqfnlgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-x-thin" /></template>
