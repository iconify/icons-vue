<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z75v7ub3f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z75v7ub3f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-time" /></template>
