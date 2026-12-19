<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vmtu2pj7i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vmtu2pj7i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:eip-group" /></template>
