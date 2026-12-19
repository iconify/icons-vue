<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/syodxpb3j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="syodxpb3j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lock-line" /></template>
