<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cx0e5abxn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cx0e5abxn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fire-simple" /></template>
