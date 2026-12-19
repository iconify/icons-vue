<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xc6h3s1ls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xc6h3s1ls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tag" /></template>
