<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p7vn5efxy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p7vn5efxy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4k" /></template>
