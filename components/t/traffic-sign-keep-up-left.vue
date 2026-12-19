<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tgbcw-7za.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tgbcw-7za"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-keep-up-left" /></template>
