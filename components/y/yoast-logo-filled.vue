<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nh0zw-btf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nh0zw-btf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yoast-logo-filled" /></template>
