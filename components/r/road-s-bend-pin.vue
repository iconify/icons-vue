<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o95cbcc4e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o95cbcc4e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:road-s-bend-pin" /></template>
