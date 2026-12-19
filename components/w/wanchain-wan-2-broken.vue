<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g-qkx9bbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g-qkx9bbe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wanchain-wan-2-broken" /></template>
