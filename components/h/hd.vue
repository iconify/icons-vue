<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xjn15q35u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xjn15q35u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hd" /></template>
