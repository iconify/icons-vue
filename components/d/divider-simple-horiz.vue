<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ghk0jubca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ghk0jubca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:divider-simple-horiz" /></template>
