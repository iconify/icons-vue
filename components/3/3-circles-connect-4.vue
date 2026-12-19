<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfx5fbboh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pfx5fbboh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-connect-4" /></template>
