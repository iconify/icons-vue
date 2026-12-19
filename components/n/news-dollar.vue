<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze01lgbyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ze01lgbyb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:news-dollar" /></template>
