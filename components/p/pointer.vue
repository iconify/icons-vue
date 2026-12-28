<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ywet-0hsv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ywet-0hsv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:pointer" /></template>
