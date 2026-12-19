<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x6fgkccik.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x6fgkccik"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:minus-bold" /></template>
