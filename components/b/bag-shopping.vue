<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/azgye9bdr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="azgye9bdr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:bag-shopping" /></template>
