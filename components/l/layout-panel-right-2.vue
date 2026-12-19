<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l96uutbiz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l96uutbiz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-panel-right-2" /></template>
