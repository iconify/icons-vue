<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zygi3-bxc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zygi3-bxc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:zel-zel-bold" /></template>
