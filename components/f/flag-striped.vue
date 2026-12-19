<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yt38hzb3r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yt38hzb3r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-striped" /></template>
