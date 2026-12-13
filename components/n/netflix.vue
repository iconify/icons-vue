<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ky4gs08fh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ky4gs08fh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:netflix" /></template>
