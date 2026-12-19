<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bvj0sgnbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bvj0sgnbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:corner-fat-right-down" /></template>
