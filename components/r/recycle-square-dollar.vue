<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ankcnef0a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ankcnef0a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-dollar" /></template>
