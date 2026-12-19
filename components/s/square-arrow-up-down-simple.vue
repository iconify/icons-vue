<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y3s9rhbxd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y3s9rhbxd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-up-down-simple" /></template>
