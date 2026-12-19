<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lfimt737e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lfimt737e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-fat-up" /></template>
