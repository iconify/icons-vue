<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yqbd6x1qe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yqbd6x1qe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-panel-left-2" /></template>
