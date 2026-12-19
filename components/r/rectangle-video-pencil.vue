<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f9uo2igoa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f9uo2igoa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-video-pencil" /></template>
