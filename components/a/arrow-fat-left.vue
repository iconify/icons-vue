<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i9u34k08k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i9u34k08k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-fat-left" /></template>
