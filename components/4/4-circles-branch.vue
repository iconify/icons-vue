<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gcj31bodk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gcj31bodk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-branch" /></template>
