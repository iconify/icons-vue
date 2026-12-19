<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xas3ijtjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xas3ijtjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:switch-circle-to-triangle" /></template>
