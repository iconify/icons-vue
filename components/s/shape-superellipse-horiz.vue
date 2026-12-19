<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tkyvmt_go.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tkyvmt_go"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-superellipse-horiz" /></template>
