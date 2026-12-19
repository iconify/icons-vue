<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vw78ejbxc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vw78ejbxc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:trending-down-up" /></template>
