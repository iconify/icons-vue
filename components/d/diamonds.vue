<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0-nh89-i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0-nh89-i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamonds" /></template>
