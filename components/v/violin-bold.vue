<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tll2419bk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="tll2419bk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:violin-bold" /></template>
