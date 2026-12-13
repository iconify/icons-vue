<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/koa_j88nb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="koa_j88nb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:cookie" /></template>
