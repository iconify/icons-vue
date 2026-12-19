<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zfx6j51zc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zfx6j51zc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-big-pencil" /></template>
