<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zhifzy27a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zhifzy27a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:headphone" /></template>
