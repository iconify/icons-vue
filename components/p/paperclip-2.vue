<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r5jl1szvl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r5jl1szvl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:paperclip-2" /></template>
