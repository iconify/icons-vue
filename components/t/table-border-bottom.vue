<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sxv2n9pdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sxv2n9pdj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-border-bottom" /></template>
