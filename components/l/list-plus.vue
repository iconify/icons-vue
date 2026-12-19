<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w6i3o89ee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w6i3o89ee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-plus" /></template>
