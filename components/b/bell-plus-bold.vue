<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xfwdjmb-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="xfwdjmb-b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bell-plus-bold" /></template>
