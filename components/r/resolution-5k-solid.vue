<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vg5hwyb5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vg5hwyb5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:resolution-5k-solid" /></template>
