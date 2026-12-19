<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l304ucczz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l304ucczz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-out-down-left-s" /></template>
