<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ytl_-8axx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ytl_-8axx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:translate" /></template>
