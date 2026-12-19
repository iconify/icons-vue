<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrt1nyb1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vrt1nyb1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-search" /></template>
