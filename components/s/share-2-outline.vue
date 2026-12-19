<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w-ip7ozlj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-ip7ozlj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:share-2-outline" /></template>
