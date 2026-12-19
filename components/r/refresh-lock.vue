<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dmyah5bfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dmyah5bfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-lock" /></template>
