<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j6sf4n49p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j6sf4n49p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil" /></template>
