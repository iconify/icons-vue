<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zj8z-0chr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zj8z-0chr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-panel-top" /></template>
