<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zed78xcev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zed78xcev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:javascript-bold" /></template>
