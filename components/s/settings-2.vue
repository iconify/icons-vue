<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hyl__xbbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hyl__xbbf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:settings-2" /></template>
