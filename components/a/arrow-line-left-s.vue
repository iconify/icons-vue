<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gsagx35ez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gsagx35ez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-line-left-s" /></template>
