<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ca17qoblx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ca17qoblx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:log-in" /></template>
