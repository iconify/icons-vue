<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipso_6cvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ipso_6cvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-ccw-dollar" /></template>
