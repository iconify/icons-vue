<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yq5ru6buo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yq5ru6buo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-vibrate" /></template>
