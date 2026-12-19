<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xwc7kdb7m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xwc7kdb7m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circles-union-horiz" /></template>
