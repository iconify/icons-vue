<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nux8i3biu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nux8i3biu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bluetooth-off" /></template>
