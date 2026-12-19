<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfl9ap7ft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfl9ap7ft"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-circle-to-circle" /></template>
