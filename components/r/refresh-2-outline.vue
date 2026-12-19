<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utkpabb6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="utkpabb6m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-2-outline" /></template>
