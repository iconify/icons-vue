<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xb2jb3mmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xb2jb3mmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:notebook" /></template>
