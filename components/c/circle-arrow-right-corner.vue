<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_7wwcnty.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_7wwcnty"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-right-corner" /></template>
