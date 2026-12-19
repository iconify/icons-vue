<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/we49i1bwe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="we49i1bwe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-close" /></template>
