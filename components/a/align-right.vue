<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t_bfmub3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t_bfmub3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-right" /></template>
