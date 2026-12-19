<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qju2h7b5l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qju2h7b5l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-angle-horiz" /></template>
