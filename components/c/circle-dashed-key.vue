<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rmmojk5kt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rmmojk5kt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-key" /></template>
