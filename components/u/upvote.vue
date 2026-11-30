<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xsbheebwx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xsbheebwx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:upvote" /></template>
