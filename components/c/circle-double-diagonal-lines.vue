<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xzk6tab2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xzk6tab2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-double-diagonal-lines" /></template>
