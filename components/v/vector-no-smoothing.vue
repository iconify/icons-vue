<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xgpvslbbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xgpvslbbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:vector-no-smoothing" /></template>
