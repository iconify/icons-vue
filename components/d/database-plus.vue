<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tg016vvwh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="tg016vvwh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:database-plus" /></template>
