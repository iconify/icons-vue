<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m36mkzc3a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m36mkzc3a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-arrows-line-horiz" /></template>
