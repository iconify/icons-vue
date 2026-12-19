<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1egykbhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1egykbhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-to-square" /></template>
