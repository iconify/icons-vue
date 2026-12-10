<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t43ldfbtl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="t43ldfbtl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-slash-bold" /></template>
