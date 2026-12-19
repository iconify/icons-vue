<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qkb6vjb1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qkb6vjb1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-circle-ccw" /></template>
