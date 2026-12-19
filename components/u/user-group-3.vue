<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zifaklbrc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zifaklbrc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-group-3" /></template>
