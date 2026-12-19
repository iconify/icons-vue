<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yz8xzkbsu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yz8xzkbsu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-free" /></template>
