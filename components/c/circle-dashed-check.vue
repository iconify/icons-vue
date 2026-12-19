<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7rmav4yf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7rmav4yf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-check" /></template>
