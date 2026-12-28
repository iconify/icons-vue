<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yq6lzrbhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yq6lzrbhu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-shield" /></template>
