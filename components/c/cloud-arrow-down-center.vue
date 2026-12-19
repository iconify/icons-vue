<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zxrym8b7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zxrym8b7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-arrow-down-center" /></template>
