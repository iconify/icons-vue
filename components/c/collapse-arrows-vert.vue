<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wexcn1bxs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wexcn1bxs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-arrows-vert" /></template>
