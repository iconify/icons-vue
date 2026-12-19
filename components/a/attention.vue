<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y4qii5-cl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y4qii5-cl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:attention" /></template>
