<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vge_18b0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vge_18b0x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-arrow-left-corner" /></template>
